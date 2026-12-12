#  s3-static-site-github-actions

A cat website that deploys itself. I push to `main`, GitHub Actions picks it up, and the new version is live on S3 without me touching the AWS console.

Simple project, but it's my first time wiring CI/CD to AWS, this project is a small experiment.

## Where I'm at

I'm learning Cloud Architecting. I've worked through IAM, S3 and VPC. Right now I'm practicing EC2.

I wanted to see how a push can turn into a live deployment, using what I already know about S3 static hosting. It's not a complex architecture.

## How it works

```
git push → GitHub Actions → aws s3 sync → S3 static website
```

`--delete` means that if I remove a file from the repo, it disappears from the bucket too.

## Images:

**Before:** the site before I pushed a change
![Before](Capture/Before.JPG)

**After:** same site after a push, with no manual upload
![After](Capture/After.JPG)

**Hosted on S3:** the live site on the bucket's website endpoint
![Website hosted](Capture/Website_hosted.JPG)

## Structure

```
├── .github/workflows/deploy.yml   # the pipeline
├── Public/                        # the cat website
│   ├── index.html
│   ├── css/styles.css
│   └── images/
└── Capture/                       # screenshots
```

## Things I learned

- Sandbox credentials are temporary. They change every session, so the secrets need refreshing before the pipeline works again.
- Linux is case-sensitive. `./public` and `./Public` are different folders on the GitHub runner, and I found that out the hard way.
- YAML is picky. `-main` and `- main` are not the same thing. One missing space and the workflow never triggered.
- In a real account I'd use an IAM role with least privilege and GitHub's OIDC integration, not long-lived access keys.
