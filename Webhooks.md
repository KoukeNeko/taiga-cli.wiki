# Webhooks

***English** · [繁體中文](Webhooks-zh-TW)*

```sh
taiga webhook create --name CI --url https://ci.example.com/taiga --secret "$WEBHOOK_SECRET"
taiga webhook list
taiga webhook view CI
taiga webhook test CI
taiga webhook edit CI --url https://ci.example.com/hooks/taiga
taiga webhook delete CI --yes
```

## Secret handling

The webhook signing secret is sent to the Taiga API and **nowhere else**. It never appears in success
output, list results, or dry runs. To rotate it, run `webhook edit --secret` again.

## Test deliveries

`webhook test` asks **the Taiga server** to send one test event and reports the delivery result the
server recorded. The CLI never connects to your third-party URL itself, so this command verifies
connectivity from Taiga to the endpoint, not from your machine.
