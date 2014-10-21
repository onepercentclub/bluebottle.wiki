# Overview of Tips and Tricks for Selenium

**Avoid Time.sleep()**

Avoid the use of time.sleep() and, instead, explicitly wait for an action or system change. For example, wait for an element to show. You can use something like this for the waiting. First check the element presence. Next, check if the element is visible:

1. Check if the element is present --> `self.assertTrue(self.browser.is_element_present_by_css('selector', wait_time=5))`. Looks if the element is present somewhere on the page.
2. Check if the element is visible --> `self.assertTrue(self.is_visible('selector'))`. The is_visible method looks for the display:none style tag. 



