# Overview of Tips and Tricks for Selenium

**Avoid Time.sleep()**

Avoid the use of time.sleep() and, instead, explicitly wait for an action or system change. For example, wait for an element to show. You can use something like this for the waiting. First check the element presence. Next, check if the element is visible:

1. Check if the element is present --> `self.assertTrue(self.browser.is_element_present_by_css('selector', wait_time=5))`. Looks if the element is present somewhere on the page.
2. Check if the element is visible --> `self.assertTrue(self.is_visible('selector'))`. The is_visible method looks for the display:none style tag. 

**IntegrityErrors **

This is not really a Selenium issue but we came across this several times. Whenever you run into errors of the form: `IntegrityError: duplicate key value violates unique constraint <table_name>`, use the SQLite 3 database for testing. I'm unsure what's causing the issue with a Postgres testing database but switching to SQLite at least allows you to continue work.