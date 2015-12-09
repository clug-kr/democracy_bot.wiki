**How To Connect To Slack**

1. Prepare your slack token
2. Request `https://slack.com/api/rtm.start?token=your_token`
3. You'll get a JSON response.
 * You can prettify it using `https://jsonformatter.curiousconcept.com/`
 * if you want to dissect into it...
4. url property will be of the form `wss://ms123.slack-msgs.com/websocket/8E5...==`
 * Host: `ms123.slack-msgs.com`
 * Port: 443 (It's a secure connection)
 * Path: `/websocket/8E5...==`
5. Create a client websocket and connect to the url
6. When it successes, you get the control of the agent
 * By **agent** I mean who owns the token in step 1
 * Now, every messages you send through the websocket is treated as the agent's messages!