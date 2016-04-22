## How it Works

1. User pastes in a Gist URL
2. We load that in PhantomJS and save the image to an S3 bucket
3. We present a page that shows a:
    * Preview of the image
    * Link to the image, to paste in
    * Link to the original Gist


## Security Consderations

* We must only browse to Github Gist URLs

## Infrastructure

* EC2 Container Service for the app
* S3 bucket for storage