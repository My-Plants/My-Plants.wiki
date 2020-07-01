## Weather API

1. Get weather data from naver by Jsoup.
2. Temperature and weather status is wrapped by <em> tag.
3. Parsing brought weather data and get specific data with <em> tag.

## Notification

#### Weather notification
1. Identify the current status through SharedPreferences to determine whether to notify according to the Switch button on/off status.
2. Read the SharedPreferences value and call the createNotification function when Recive is included (state on).
3. Depending on the parsing weather data, display the appropriate push notification.

#### Water cycle notification
1. Read the nickname and date (the date of plant addition) from sql.
2. Save the current date for water cycle calculation as well.
3. Calculate the two dates saved and post a push notification that today is a watering day.

## Diary
1. Define calendar class and get now date.
2. By checkedDay method, check whether each day has diary note.
3. User can upload text type and image type diary for each day.