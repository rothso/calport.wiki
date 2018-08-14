Notes, in case I decide to come back to this project:

## Changes

Instead of asking the user for their username and password to log into MyWings, maybe instead just ask users to manually enter all their course codes and then scrape the [public listings](https://banner.unf.edu/pls/nfpo/bwckctlg.p_disp_listcrse?term_in=201880&subj_in=MAC&crse_in=2312&schd_in=) for the calendar data.

## How-to

###### Integrate with Google Calendar
* https://developers.google.com/google-apps/calendar/quickstart/go
* https://jacobmartins.com/2016/03/08/practical-golang-using-google-drive-and-calendar/
* Look up the EventBrite UX

###### Open the browser from the command line (for OAuth)

* https://github.com/burnash/gspread/wiki/How-to-get-OAuth-access-token-in-console%3F
* https://stackoverflow.com/questions/13317987/authorizing-command-line-tool-to-consume-google-apis-through-oauth2-0-or-anythi
* https://www.pmg.com/blog/logging-facebook-oauth2-via-command-line-using-python/
* https://jacobmartins.com/2016/02/29/getting-started-with-oauth2-in-go/