## Initial setup

1. Fork the project to create your own copy of the codebase.

2. Clone the forked project to your local machine using a Git client.

```bash
git clone https://github.com/[your_username]/[project_name].git
```

3. Create a new configuration file, such as setting.json, and add the following content to it:

```json
{
    "email_username": "gmail_sender@gmail.com",
    "email_password": "aaaa bbbb cccc dddd",
    "alias": {
        "you_email": "you_email@example.com"
    }
}
```

4. Open the project in your preferred code editor.

### For Intellij

Add a new configuration in the code editor with the following CLI arguements:

-   `-run dev`
-   `-file <path_to_config_file>` with the actual path on your local machine

![image](https://user-images.githubusercontent.com/31635811/206978559-dacbce95-2873-4748-8e65-99f2b4bff2ae.png)

Run the application.