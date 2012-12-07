It's important that we're all of the same page of the object layout and needed libraries. This all may be obvious, but it can't hurt to have it explicitly written.

Since Google Voice has no real API, and the calls can change at anytime, we need to stay modular.

# Modules

## Database Backend

Keeps the database calls and functions separate. We need to store the data for offline use.

Question: Which database library do we want to use?

## API Library

Keeps the URLs and tokens (which we have no control over) separate from the needed function calls.

Question: Which network library do we want to use? The calls will be pretty simple, and there won't be any large file downloads.

## UI Frontend

Combine these two into a pretty interface.