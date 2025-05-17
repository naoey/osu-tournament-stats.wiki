The repository includes a script to auto-update the application on creating new releases on GitHub. This is done by setting up an appropriate WebHook on GitHub and handling it on the server.

Using https://github.com/adnanh/webhook.

Example service:
```
[Unit]
Description=Webhooks
After=network.target

[Service]
ExecStart=/var/www/webhooks/webhook -hooks /var/www/webhooks/hooks.json -hotreload -verbose
User=naoey
Group=naoey
Environment="OTS_NOTIFICATIONS_WEBHOOK_URL=<url_here>"
WorkingDirectory=/home/naoey

[Install]
WantedBy=multi-user.target
```

`hooks.json` file:
```json
[
  {
    "id": "tag",
    "execute-command": "/var/www/webhooks/commands/tag",
    "command-working-directory": "/var/www/osu-tournament-stats",
    "pass-arguments-to-command": [
      {
        "source": "payload",
        "name": "ref"
      },
      {
        "source": "payload",
        "name": "repository.name"
      }
    ],
    "trigger-rule": {
      "and": [
        {
          "match":
          {
            "type": "payload-hmac-sha256",
            "secret": "<secret_from_github>",
            "parameter":
            {
              "source": "header",
              "name": "X-Hub-Signature-256"
            }
          }
        },
        {
          "match":
          {
            "type": "value",
            "value": "create",
            "parameter":
            {
              "source": "header",
              "name": "X-GitHub-Event"
            }                                                                                                                                                        }                                                                                                                                                        },
        {
          "match":
          {
            "type": "value",
            "value": "tag",
            "parameter":
            {
              "source": "payload",
              "name": "ref_type"
            }
          }
        }
      ]
    }
  }
]
```

Tag command:
```sh
#!/bin/bash

echo "Running app redeploy for $2 with ref $1"

cd /var/www/$2

if [ -f "update.sh" ]
then
  echo "Running update.sh"
  bash update.sh $1
fi
```