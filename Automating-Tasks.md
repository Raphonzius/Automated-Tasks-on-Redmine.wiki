# Automating Tasks

## Requirements

1. Basic Linux knowledge
   1. Creation of Shell Scripts
   2. Cron Scheduler
   3. Understanding of using the cURL (Client URL)

2. Redmine Administrator Access
   1. `Enable` its REST web service

## UML - Sequence Diagram

> ![sequenceDiagram](https://github.com/user-attachments/assets/f4d12403-0551-49ab-9728-e677bfef5fc4)


## Build

> You can follow this same cake recipe on a Windows Server, yet you would use Task Manager and Batch Script.

1. On Redmine, enable its RESTful API;
   1. Log in;
   2. Enter the Administration tab;
   3. Navigate it through `Settings` and then `API`;
   4. `Enable` its REST web service.
   
   2. At an environment of your choice we're going to implement a simple script;
      > The Script will act as a Controller requesting the @data from a Payload File and proceeding with a cURL **[POST]** operation.
   
      1. Create the dir in which the Script will be stored and executed;
         1. ```Shell
            sudo mkdir /opt/scripts
            ```
      2. Create the dir in which the Payloads will be stored;
         1. ```Shell
            sudo mkdir /opt/scripts/payloads
            ```
      3. Create the Script
         1. ```Shell
            sudo vi /opt/scripts/post_issue_to_redmine.sh
            ```
         2. ```Shell
            #!/bin/bash

            curl -X POST \
               --location 'http://127.0.0.1/issues.json' \
               --header 'Content-Type: application/json' \
               --header 'X-Redmine-API-Key: '$1'' \
               --data '@'$2
            ```
            
         3. This Script sends a **[POST]** request to the Redmine API using cURL to create a new issue with the specified data from a JSON file located at `$temp_payload` (a copy of the original payload which will be used as a template). The `X-Redmine-API-Key` header authenticates the request.
         
         > I have already enhanced the functionality of that script. However, since the IMP was recommended by my Senior Developer, I felt it would be inappropriate to publish his code here.

      4. Create the Payload
         > As mentioned the Payload will act as an Entity, which will be a template of the data transferred.
         
         1. ```Shell
            sudo vi /opt/scripts/payloads/sample.json
            ```
         
         2. ```JSON
            {
                "issue": {
                  "project_id": 1, 
                  "tracker_id": 1, 
                  "priority_id": 1, 
                  "subject": "API Scheduled Issue", 
                  "description": "This issue was created by a scheduled routine sent through Redmine API.", 
                  "assigned_to_id": 1, 
                  "due_date": "current_date" 
               }
            }
            ```
      5. Setting up its Cron Table Schedule
         1. ```Shell
            sudo crontab -e
            ```
         2. ```Shell
            # m h  dom mon dow   command
            30 12 * * 1-5 /opt/scripts/post_issues_to_redmine.sh {X-Redmine-API-Key Value} /opt/scripts/payloads/sample.json

            # If you desire it, you can direct the bash script to a log file by implementing (on the end of the scheduled command) `>> /path/to/file.log`.
            # As well as, implement a logrotate policy, improving overall best practices for the log lifecycle.
            ```