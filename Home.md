Welcome to the planning-service wiki!

Running Dynamo Db Locally

Setup Docker

docker run -p 8000:8000 amazon/dynamodb-local

Domain model
Workspaces
Name
WorkspaceId

Plans
WorkspaceId
Name
PlanId

Tasks
PlanId
TaskId
TaskDetails