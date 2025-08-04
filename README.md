<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CometChat Widget</title>
  <script src="https://widget-js.cometchat.io/v3/cometchatwidget.js"></script>
</head>
<body>
  <script>
    // Replace these values with your own from CometChat
    const appID = "YOUR_APP_ID";
    const region = "YOUR_REGION"; // e.g. "us"
    const authKey = "YOUR_AUTH_KEY";
    const uid = "YOUR_USER_ID"; 
    document.addEventListener("DOMContentLoaded", function () {
      CometChatWidget.init({
        appID: 2797766cddee0cee,
        appRegion: in,
        authKey: 486362e1f20fab7cbb7f76288f16f29bb268cee8,
      }).then(() => {
        CometChatWidget.login({ uid: 68900eb53b8517c2e1d689f9 }).then(() => {
          CometChatWidget.launch({
            docked: true,
            alignment: "right",
            roundedCorners: true,
            height: "500px",
            width: "300px",
          });
        }).catch((error) => {
          console.log("Login failed", error);
        });
      }).catch((error) => {
        console.log("Widget init failed", error);
      });
    });
  </script>
</body>
</html>
