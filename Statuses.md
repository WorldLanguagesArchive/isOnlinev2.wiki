# Sending

## When loading a page
Status: online<br>

## After loading a page 4 minutes ago, checked every 10 seconds:
### If in the past 4 minutes no new pages were loaded & last absent request wasn't sent in the last 2 minutes
Status: absent<br>

# Detection

## If last status was "Online"

Less than 5 minutes ago: online<br>
More than 5 minutes ago: offline<br>

## If last status was "Absent"
Less than 3 minutes ago: absent<br>
More than 3 minutes ago: offline<br>
