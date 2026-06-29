[Instagram Explore Publications Scraper](https://apify.com/saswave/instagram-explore-publications-scraper?fpr=data)

## Instagram Explore Publications Scraper

Generate a list of publication from the Explore "For you"

Access their data: caption, likes, comments, location, date, instagram id, facebook id, music information, location ..

Helps you scale analytics on instagram publications and social networks overall

## How to extract cookies from your browser

![Screenshot cookies extraction](https://images.apifyusercontent.com/7adsQrE8fn3V0SNqRrCAsFHoJKm_-lgCaGLeJ58o4rs/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL2RldnNhc3dhdmUvYXNzZXRzLXNhc3dhdmUvcmVmcy9oZWFkcy9tYWluL0luc3RhZ3JhbV9jb3B5X2Nvb2tpZXMucG5n.webp)

- install EditThisCookie chrome extension
- login to your account and go to your instagram home page
- Use the extension and click "export"
- Paste the cookies in the input "cookies" from the actor

The apify documentation has a tutorial on how to do it with screenshots, [https://docs.apify.com/tutorials/log-in-by-transferring-cookies#export-your-cookies](https://docs.apify.com/tutorials/log-in-by-transferring-cookies#export-your-cookies) go to the export your cookies section

## Inputs

- cookies: a list of cookies exported to your clipboard with the chrome extension "EditThisCookie" from your session while logged in instagram

## Outputs sample

```
{
  "url": "https://www.instagram.com/p/C5kQ_VFLps2/",
  "reel_id": "C5kQ_VFLps2",
  "reel_pk": "3342871544122481462",
  "organic_tracking_token": "eyJ2ZXJzaW9uIjo1LCJwYXlsb2FkIjp7ImlzX2FuYWx5dGljc190cmFja2VkIjp0cnVlLCJ1dWlkIjoiMzY3Y2NhMzBmOWY3NDMxMmIyNGVjNDc5YTkyMTRmNDgzMzQyODcxNTQ0MTIyNDgxNDYyIiwic2VydmVyX3Rva2VuIjoiMTcxMjgzODU0NjE2NXwzMzQyODcxNTQ0MTIyNDgxNDYyfDEzNDc2NDc5NjA4fDQ5ZTdhMzkxMDc5YTFmZDNlZTBhYTZiNzM0ZmQ1Y2U1MDk2NGMxODQ0ZjAzNzM5NmFjNGY1ZjdjODZlNWE2M2MifSwic2lnbmF0dXJlIjoiIn0=",
  "actor_username": "asianhappyhour",
  "actor_fb_id": "17841406513504414",
  "actor_insta_id": "6675313116",
  "actor_is_verified": false,
  "owner_username": "asianhappyhour",
  "owner_insta_id": "6675313116",
  "fb_aggregated_like_count": 0,
  "fb_aggregated_comment_count": 0,
  "location": "",
  "publication_type": "clips",
  "commercial_status": "not_commercial",
  "location_fb_place_id": "",
  "location_address": "",
  "location_city": "",
  "location_lng": "",
  "location_lat": "",
  "creation_date_utc": "2024-04-10 03:58:36",
  "timestamp": "2024-04-10T03:58:36.000Z",
  "device_date_utc": "",
  "device_timestamp": 1712721361973267,
  "integrity_review_decision": "pending",
  "likes": 430,
  "comments": 32,
  "views": 30298,
  "caption": "Dating in 2024 be like 😩👩🏻‍❤️‍👨🏻 has dating been hard for you recently? \n\n👉 Follow @asianhappyhour for more contents. \n\n📹: @hanavocado_ \n\n#dating #datingmemes #funnyvideos",
  "music_artist": "",
  "music_title": "",
  "music_is_explicit": "",
  "music_is_trending": "",
  "audio_artist_username": "asianhappyhour",
  "audio_artist_id": "6675313116",
  "audio_title": "Original audio",
  "audio_is_explicit": false,
  "audio_is_trending": false
```