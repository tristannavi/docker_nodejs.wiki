Welcome to the docker_nodejs wiki!  
To automate pulls after new image is pushed, use watchtower
` docker run -d --name watchtower -e WATCHTOWER_TRACE=true -e WATCHTOWER_DEBUG=true -e WATCHTOWER_POLL_INTERVAL=true -v /var/run/docker.sock:/var/run/docker.sock containrrr/watchtower untitled_node-app_1
`