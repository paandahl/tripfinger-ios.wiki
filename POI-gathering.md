# Algorithm

* Check the attractions section of wikivoyage, delet not interesting ones. For interesting attractions add google coordinates and pictures. 
* Go throug TripAdvisor.com and choose 30 first in the list of sights/museums/parks.
* Go throug Booking.com and Hostelworld.com, calculate the average prise for 2 people for 1 night, according to this information make a list of 30 budget options (including low-rating), 30 middle-class options (exept low-rating) and 30 luxury options.
*  Check Shooow.me and Free-travels.ru for unique sights (available only in russian).
* Add unique sights according to your travelings.
* Add 30 activities from Getyourguide.com.
* Make a list of free attractions/activities.


# Hotel-algorithm

Calculate median price for the bottom 5%.
Calculate median.

Max-price for budget will be the average of those two numbers.

Budget: Sort by price, and start from bottom. Everything that has more than 8.0 is included - until 30 hotels are selected, or max-price is reached. If there are still not 30 by the time the max-price is reached, sort the remaining ones by price, minimum rating 7.

Max-price for midrange will be the median price.
Everything between this price, and where the budget stopped, will be sorted by rating - and the top 30 will be selected, with a minimum rating of 7.

Everything else will be sorted, and selected by rating.

