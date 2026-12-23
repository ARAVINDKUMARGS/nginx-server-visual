# Nginx Server visual

An animated, beginner-friendly walkthrough of how **NGINX** serves a Streamly (Netflix-inspired) landing page from an **AWS EC2** instance. Built for AWS Cloud Support Engineer interview prep. No build step: plain HTML, CSS and JavaScript.

> The landing page is an original demo with original visuals. It is not affiliated with or endorsed by Netflix.

**#buildwithCloud-Messenger** | [LinkedIn](https://www.linkedin.com/in/ulhas-narwade-aws-certified-devops) | [GitHub](https://github.com/Cloud-Messenger)

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server 8000` and visit http://localhost:8000.

## The 9 steps
1 AWS EC2, 2 Security Group, 3 Connect to EC2, 4 Install NGINX, 5 Start NGINX, 6 Website Files, 7 Browser Request, 8 NGINX Response, 9 Troubleshooting. Steps auto-play every 5 seconds; use Pause, Reset, or click a step.

## Deploy the real site on EC2 (Amazon Linux 2023)
1. Launch an EC2 instance (AL2023, t3.micro) with a public IPv4 address.
2. Security group inbound: TCP 80 from 0.0.0.0/0, TCP 22 from `<your-ip>/32`.
3. Connect and install:
```bash
chmod 400 mykey.pem
ssh -i mykey.pem ec2-user@<EC2_PUBLIC_IP>
sudo dnf update -y
sudo dnf install nginx -y
sudo systemctl enable --now nginx
systemctl status nginx
```
4. Copy your site files:
```bash
scp -i mykey.pem -r ./site/* ec2-user@<EC2_PUBLIC_IP>:/tmp/site/
sudo cp -r /tmp/site/* /usr/share/nginx/html/
sudo chmod -R o+r /usr/share/nginx/html
```
5. Visit `http://<EC2_PUBLIC_IP>`.

### Troubleshooting
```bash
sudo systemctl status nginx        # is it running?
sudo ss -tlnp | grep :80           # is port 80 listening?
curl http://localhost              # works locally? then check network
sudo tail -n 50 /var/log/nginx/error.log
```
Also check the security group allows port 80 and that you use the current public IP (it changes if you stop/start without an Elastic IP).

## Publish on GitHub Pages
1. Create a new public repository on GitHub named `nginx-server-visual`.
2. Upload all files from this folder (keep `.nojekyll`), or:
```bash
git init && git add . && git commit -m "Nginx Server visual"
git branch -M main
git remote add origin https://github.com/Cloud-Messenger/nginx-server-visual.git
git push -u origin main
```
3. Repository **Settings > Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute, open `https://cloud-messenger.github.io/nginx-server-visual/`.

## Interview questions this covers
Security group vs NACL (stateful vs stateless), why SSH should be restricted, what `systemctl enable` does, NGINX web root, 502/403/404 causes, how `curl localhost` isolates network from application issues.

## License
MIT
