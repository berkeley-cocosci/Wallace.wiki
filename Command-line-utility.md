Wallace is executed from the command line with the following commands:   
* [`wallace verify`](#logs)
* [`wallace debug`](#debug)
* [`wallace sandbox`](#sandbox)
* [`wallace deploy`](#deploy)
* [`wallace logs`](#logs)
* [`wallace status`](#status)
* [`wallace export`](#export)
* [`wallace summary`](#summary)
* [`wallace qualify`](#qualify)

###verify
Verifies that a directory is a Wallace-compatible app.

###debug
`--verbose`   
Runs the experiment locally. If `--verbose` is included more detailed logs are printed to the command line.

###sandbox   
`--verbose`   
`--app <name>`   
Runs the experiment on MTurk's sandbox using Heroku as a server. If `--verbose` is included more detailed logs are printed to the command line. If `--app` is specified the app on heroku will have that name.

###deploy
`--verbose`   
`--app <name>`   
Runs the experiment live on MTurk using Heroku as a server. If `--verbose` is included more detailed logs are printed to the command line. If `--app` is specified the app on heroku will have that name.

###logs
Opens the Wallace logs in Papertrail.

###status
Returns the status of an experiment.

###export
Saves a directory with the data and server logs from a deployed experiment.

###summary
`--app <app-id>`   
Prints a summary of the participant table to the command line. You must specify the app id.

###qualify   
`--qualification <qualification_id>`   
`--value <value>`   
`--worker <worker_id>`   
Assigns the qualification with the specified `qualification_id` to the worker with the specified `worker_id` with the specified `value`. This is useful when compensating workers if something goes wrong with the experiment.