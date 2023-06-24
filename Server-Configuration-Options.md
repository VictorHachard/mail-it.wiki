# Server Configuration Options

```json
{
    "access_control_allow_origin_url": [
        "https://example.com"
    ],
    "user_agent_simplified": true,
    "logs_password": "your_logs_password",
    "email_username": "gmail_sender@gmail.com",
    "email_password": "aaaa bbbb cccc dddd",
    "alias": {
        "you_email": "you_email@example.com"
    }
}
```

### access_control_allow_origin_url
This option specifies the URLs allowed to access the server. In the example, only requests from "https://example.com/" are allowed.
### user_agent_simplified
This option specifies the URLs allowed to access the server. In the example, only requests from "https://example.com/" are allowed.
### logs_password
This option represents the password required to access the /logs endpoint.
### email_username
This option sets the email account to be used for sending email messages. In the example, "gmail_sender@gmail.com" is used.
### email_password
This option represents the password for the email account used to send email messages. The password value is "aaaa bbbb cccc dddd" in the example.
### alias
This option allows the sender to use aliases for email recipients. The example shows an alias "you_email" mapped to "you_email@example.com".
