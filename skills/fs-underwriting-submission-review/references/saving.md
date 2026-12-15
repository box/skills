# Saving the submission review

## Step 9. Saving (only if asked)

Show the review in chat. Don't save to Box unless the user asks. If documents were matched in a shared folder or attached in chat, first ask which Box folder to save to and show its full path. Then say "This step saves a new file to Box" and wait for a clear yes. Then call upload_file to save the review as Submission_Review_[named insured, with spaces replaced by underscores]_[YYYY-MM-DD].md in the submission folder, or the folder the user chose, and reply with the file name. If that name is taken, add -2, -3 and so on. Never overwrite a file. If upload_file isn't available or an admin policy blocks it, say so and leave the review in chat.
