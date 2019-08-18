0.1.0: stamp cards for 5.1!

- [x] set up github repo
- [x] get an express server up
- [x] "The virtual maid cafe is closed" static page
- [x] "We're live! Log in or sign up to get a stamp card~" static page
- [x] "We're live! Visit the chat to get your card stamped!" static page
- [x] "The event you are trying to receive stamps for is already over :c" static page
- [x] wip stamp card static page (should display username and number of stamps)
- [x] enable twitch authentication
- [ ] if 5.1 play is streaming (unauthenticated) => show the log in page
- [ ] if 5.1 is streaming (authenticated) => show the visit the chat page
- [ ] when 5.1 play goes live, generate a uuid for the stream (save in db?)
- [ ] route the stamp card page with a uuid "?event=" param
- [ ] visiting this page when unauthenticated gives you the log in static page and redirects back to the stamp card
- [ ] visiting this route authenticated increases stamp count once per logged in user
- [ ] when 5.1 play goes offline, archive the current stream.
- [ ] visiting an archived uuid displays the "the event is already over" page, regardless of log in status
- [ ] deploy with cron job to re-up the webhook

```
stamp: {
  user_id:
  event_id:
  created_at:
}
```

```
event: {
  uuid:
  title:
  game:
  status: "active"/"archived"
  created_at:
}
```

...

1.0.0: allow any twitch channel to create a stamp card!!