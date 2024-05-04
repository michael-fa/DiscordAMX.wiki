[Home](Home) ▸ [Natives](Natives) ▸ **Core**

#### <a name="printc">printc`(msg[])`</a>
>* **Parameters:**
>    * `msg`: The text to print, handled by DiscordAMX first **(printf, print are AMX default ones, use them too!)**
>* **Returns:**
>    * Always 1.

***


#### <a name="SetTimer">SetTimer`(callback[], interval, bool:repeat = false)`</a>
>* **Parameters:**
>    * `callback`: A string containing the callback name that should be called each time the timers runs out.
>    * `interval`: Milisecond duration time of the timer. 
>    * `bool:repeat`: Boolean (TRUE OR FALSE) if the timer should repeat using the above declared interval.
>* **Returns:**
>    * Always 1 until complete failure to initiate a timer.


***


#### <a name="SetTimerEx">SetTimerEx`(callback[], interval, bool:repeat = false, format[], {Float,_}:...)`</a>
>* **Parameters:**
>    * `callback`: A string containing the callback name that should be called each time the timers runs out.
>    * `interval`: Milisecond duration time of the timer. 
>    * `bool:repeat`: Boolean (TRUE OR FALSE) if the timer should repeat using the above declared interval.
>    * `format`: Special format indicating the types of values the timer will pass.
>    * `{Float,_}:...`: Indefinite number of arguments to pass (must follow format specified in previous parameter)
>* **Returns:**
>    * Always 1 until complete failure to initiate a timer.

<div style="background-color: #f0ad4e; /* Yellow background color */
            border-radius: 20px; /* Rounded corners */
            text-align: center; /* Center-align text */
            color: white; /* White text color */
            font-size: 24px; /* Adjust font size as needed */
            padding: 20px; /* Add padding for spacing */
            box-shadow: 0px 0px 10px black; /* Black shadow */
            width: 300px; /* Set width */
            height: 150px; /* Set height */
            display: flex; /* Flexbox for centering */
            justify-content: center; /* Center horizontally */
            align-items: center; /* Center vertically */
            ">
    <b>Example</b><br>SetTimerEx("Test", 1000, true, "siif",  "Passed string", 1337, 69, 8.1);
</div>


<table class="tg">
<thead>
  <tr>
    <th class="tg-0lax"><span style="font-weight:bold;text-decoration:underline">Specifier</span></th>
    <th class="tg-0lax"><span style="font-weight:bold;text-decoration:underline">Meaning</span></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax">i</td>
    <td class="tg-0lax"><span style="font-style:italic">Integer</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">f</td>
    <td class="tg-0lax"><span style="font-style:italic">Float</span></td>
  </tr>
  <tr>
    <td class="tg-0lax">s</td>
    <td class="tg-0lax"><span style="font-style:italic">String</span></td>
  </tr>
</tbody>
</table>


***


#### <a name="KillTimer">KillTimer`(timerid)`</a>
>* **Parameters:**
>    * `timerid`: The timer id, as integer.
>* **Returns:**
>    * 1 when timer found. 0 if not.


***

#### <a name="strformat">strformat`(dest[], size=sizeof dest, bool:pack=true, const format[], {Fixed,Float,_}:...)`</a>
>* **Parameters:**
>    * `dest`: The destination to copy the formatted text to.
>    * `size`: The destination's size.
>    * `pack`: Should the string be packed? true or false.
>    * `format`: The formatted string.
>    * `{Fixed,Float,_}:...`: All the values formatted into destination.
>* **Returns:**
>    * Always 1.

❗ This is a PAWN CORE function, not implemented by DiscordAMX. You can use plenty of CORE functions that come with pawn!

***

#### <a name="gettimestamp">gettimestamp`()`</a>
>* **Parameters:**
>    * None.
>* **Returns:**
>    * The UNIX time (seconds) as integer.

***


#### <a name="LoadScript">LoadScript`(script[])`</a>
>* **Parameters:**
>    * `script[]`: The name of the script's AMX file inside /scripts/
>* **Returns:**
>    * 1 if loaded, 0 if not.

***

#### <a name="UnloadScript">UnloadScript`(script[])`</a>
>* **Parameters:**
>    * `script[]`: The name of the script that has been loaded previously.
>* **Returns:**
>    * 1 if unloaded successfully, 0 if not.


***

This function does a simple thing; Comparing two strings.
#### <a name="strequals">strequals`(string[], compare[], ignorecase = true);`</a>
>* **Parameters:**
>    * `string`: The string to compare from.
>    * `compare`: The string to compare it with.
>    * `ignorecase`: If higher/lower-case letters should be treated equal.
>* **Returns:**
>    * 1 if strings are equal, 0 if not.

***

This function calls a remote function in any loaded script.
#### <a name="CallRemoteFunction">CallRemoteFunction`(function[], format[], {Float, _}:...)`</a>
>* **Parameters:**
>    * `function`: The name of the function to call.
>    * `format`: The parameter's types, i(nteger), f(loat) and s(tring), in a string.
>    * `{Float,...}`: The values to pass.
>* **Returns:**
>    * This function always returns 1.