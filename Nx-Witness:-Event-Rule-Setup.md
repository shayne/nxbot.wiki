# Event Rule Setup

The following guide assumes you've already installed and configured [Nx Witness](https://www.networkoptix.com/nx-witness/) for traditional use.

NxBot can receive motion events from Nx Witness in the form of HTTP requests. When configuring NxBot, you can specify the HTTP port that it listens on: `HTTP_IP_PORT` (env) / `http_ip_port` (yaml).

See the [main Wiki](./#config-variables) for more help configuring NxBot.

## Nx Witness Configuration

The following guide will walk you through setting up Nx Witness to send motion events for a single camera. To setup multiple cameras, simply repeat this process for each additional camera.

1. Obtain the ID for the camera you wish to send motion events

    ![image](https://user-images.githubusercontent.com/47304512/52290888-f6a44400-2925-11e9-8d7f-dec9e6872201.png)

    Right click and choose "Camera Settings"

    ![image](https://user-images.githubusercontent.com/47304512/52290932-120f4f00-2926-11e9-8e47-e1a71c991282.png)

    Click the "Advanced" tab

    ![image](https://user-images.githubusercontent.com/47304512/52290981-310de100-2926-11e9-9495-546b256b0d73.png)

    > NOTE: If you haven't already configured your motion zone/sensitivity, do so via "Motion" tab on this window.

    The "Camera ID" is listed at the top of this screen, click the copy icon and paste the camera ID for use later in the guide.

    ![image](https://user-images.githubusercontent.com/47304512/52291077-6adee780-2926-11e9-8edb-eba7899fc043.png)

    > NOTE: Keep this camera window open for the next step

2. Create the Event Rule

    > NOTE: Each camera will need it's own event rule

    From the already open camera window, click "Camera Rules..." located at the bottom of the window

    ![image](https://user-images.githubusercontent.com/47304512/52291277-df198b00-2926-11e9-98e0-5a17b5104da1.png)

    Click the "+ Add" button

    ![image](https://user-images.githubusercontent.com/47304512/52291341-fc4e5980-2926-11e9-9869-a4d1f832ab27.png)

    A new event rule will be added and, by default, will look like this:

    ![image](https://user-images.githubusercontent.com/47304512/52291449-361f6000-2927-11e9-9290-1e9fa50ae159.png)

3. Configure the Event Rule

    Starting on the left side, "Event" section...

    Change the "When" drop-down to "Motion on Camera"

    ![image](https://user-images.githubusercontent.com/47304512/52291625-9dd5ab00-2927-11e9-9701-cf1d9ecf7804.png)<br>
    *Make sure "Starts" is selected to the right of "Motion on Camera"*

    Click the "At" drop-down that says "<Any Camera>"

    ![image](https://user-images.githubusercontent.com/47304512/52291728-e0978300-2927-11e9-9e9d-3d85ea75a232.png)

    From this window, click the check-box next to the camera we identified in the first step, then, click "OK".

    ![image](https://user-images.githubusercontent.com/47304512/52291767-fd33bb00-2927-11e9-87f0-64b92e908be8.png)

    On the right side, "Action" section...

    Click the "Do" drop-down and select "Do HTTP request"

    ![image](https://user-images.githubusercontent.com/47304512/52291844-2fddb380-2928-11e9-89f1-ef15659b5e97.png)

    Fill out the following values for the action:

    * **HTTP URL**: `http://<your-nxbot-ip>:<port>/`<br>
       *This is the `HTTP_IP_PORT` (env) / `http_ip_port` (yaml) config value from the NxBot config*
    * **HTTP content**: `<camera-id>`<br>
        *This is the camera ID that we copied down in the first step*
    * **Content type**: `text/plain`
    * **Request type**: `POST`

    *Everything else can be left at default value*

   ![image](https://user-images.githubusercontent.com/47304512/52292152-ed68a680-2928-11e9-911f-c02d43e8f9d0.png)

    Optionally, you can add a comment to the bottom "Comments:" field, like "NxBot Front Door Motion".

    Click "Apply" then "OK".

    The event is now successfully configured and should be up and running.