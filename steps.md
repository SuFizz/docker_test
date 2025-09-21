#first start without index.html

#Try docker build without -t

docker build -t base_website:0.1 ~/k8s/docker_test/

docker run base_website:0.1 -p 8080:80