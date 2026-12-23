# AWS Cloud Practitioner Reviewer: Practice Exams, Study Guide and Flashcards

## Live Demo

[Open AWS Cloud Practitioner Reviewer](https://d2k4hd68y2u0n.cloudfront.net/)

Github : https://allenalfonso.github.io/CloudPractitionerReviewer/

CloudPractitionerReviewer is a browser-based AWS Cloud Practitioner study hub for reviewing core AWS services and preparing for the certification exam. Practice with questions, explore the study guide, and use flashcards while tracking progress in your browser.


## Features
- Practice exams (20 or 65 questions) with a timer, pause, flags and keyboard shortcuts
- Question sheet that marks all 591 questions as right, wrong or not seen, weakest topics first
- Review of every past exam, with a link to the notes for each question
- Study guide with 13 modules
- 73 flashcards for core AWS services
- Light (Paper) and dark (Ink) themes
- LocalStorage persistence for progress and history

## How To Use
1. Open the [live CloudFront deployment](https://d2k4hd68y2u0n.cloudfront.net/) in your browser.
2. Pick the 20 or 65 question exam, or open the Study guide and Flashcards from the menu.
3. Your last ten results are saved in your browser.


## Notes
- This project is a static HTML app. No backend is required.

## Production deployments

GitHub Actions deploys on updates to `main`, including pull request merges and direct pushes. The workflow takes the current `index.html` from `main`, uploads it to S3, refreshes `/` and `/index.html` in CloudFront, and verifies the live page against the file it uploaded.

The GitHub environment `cloudfront-production` supplies `AWS_DEPLOY_ROLE_ARN`, `AWS_DEPLOY_REGION`, `AWS_SITE_BUCKET`, and `AWS_CLOUDFRONT_DISTRIBUTION_ID`. The AWS role uses GitHub OIDC for temporary credentials and has access to the site's `index.html` object and CloudFront invalidations.

