
docker rm -f myapp || true
condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')

docker ps -q --filter "name=myapp" | xargs -r docker stop

docker ps -aq --filter "name=myapp" | xargs -r docker rm
