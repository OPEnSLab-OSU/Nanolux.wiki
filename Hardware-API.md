## NanoLux API Documentation ##

This document is designed to aid developers in utilizing the **Nanolux** web API to add functionality to the open-source AudioLux device.

### Overview ###

The API is split into two parts: the part residing on the microcontroller and the part residing inside a JavaScript application. The API is designed to work with the supplied web and mobile apps, but any developer can create their own front-end to the device.

GET requests are relatively simple. Some GET requests in the API require an added string query. The function on the ESP32 side will package all relative data into a return package, and send it back to the JavaScript side.

PUT requests are more complex. The sender (JavaScript) must package all needed information into a single structure, then supply it to the API call. The ESP32 will receive that package, unpack it, then assign all variables the new values they need from that package.

Each API call will be structured as seen below:

----------

**API_EXAMPLE**

ESP32: *C FUNCTION CALL NAME*

- VARIABLE NAME 1 -> JSON HEADER 1
- VARIABLE NAME 2 -> JSON HEADER 2
- VARIABLE NAME 3 -> JSON HEADER 3
- VARIABLE NAME 4 -> JSON HEADER 4

**OR, IF NESTED JSON**

- ITEM
	- SUBITEM 1
	- SUBITEM 2
	- SUBITEM 3
	- SUBITEM 4

JavaScript: *JS FUNCTION CALL NAME*

Query: QUERY NAME

Description: Any relevant information will go here.

---

### Regular API ###

This section provides API endpoints to access data related to the LED strip. Most functionality for most users will be included in this section. The relevant files are api.h and api.js.

---

**Pattern List GET Request**

ESP32: handle\_patterns\_list\_request

- pattern\_list
	- index
	- name

JavaScript: getPatternList()

This function returns the index and associated string name for each pattern. The object returned to the JavaScript side is a nested JSON document. If the user stores the output of the API call in a variable named "patterns," then the JSON could be mapped into a list of options as such:
	
	const patternOptions = patterns.map(p => {
	    return <option key={p.index} value={p.index}>
	        {p.name}
	    </option>
	});

---------

**Loaded Subpattern GET Request**

ESP32: handle\_loaded\_subpattern\_get\_request

- subpattern.idx -> idx
- subpattern.brightness -> brightness
- subpattern.smoothing -> smoothing

JavaScript: getLoadedSubpattern(subpattern\_id)

Query:

- subpattern: The ID of the running subpattern to get information from (between 1 and NUM\_SUBPATTERNS)

This API call obtains all parameters of the currently-running subpattern the user wishes to access. It is possible to access subpatterns that aren't currently running on the LED strip, but still have stored data on the device. If the user has a React state named data with a set function named setData storing a JavaScript dictionary, all data can be loaded into that dictionary state with the following code:

	getLoadedSubpattern(subpattern).then(data => {setData(data)})

---

**Loaded Pattern Settings GET Request**

ESP32: handle\_loaded\_pattern\_settings\_get\_request

- loaded\_pattern.subpattern\_count -> subpattern\_count
- loaded\_pattern.alpha -> alpha
- loaded\_pattern.mode -> mode
- loaded\_pattern.noise_thresh -> noise

JavaScript: getLoadedPatternSettings()

This API call returns all settings that apply to the running pattern (and by extension all running subpatterns as well). If the user has a React state named data with a set function named setData storing a JavaScript dictionary, all data can be loaded into that dictionary state with the following code:

	getLoadedPatternSettings().then(data => setData(data))

---

**System Settings GET Request**

ESP32: handle\_system\_settings\_get\_request

- config.length -> length
- config.loop_ms -> loop
- config.debug_mode -> debug

JavaScript: getSystemSettings()

This API call returns all "system level" settings. If the user has a React state named data with a set function named setData storing a JavaScript dictionary, all data can be loaded into that dictionary state with the following code:

	getSystemSettings().then(data => setData(data))

---

**Loaded Subpattern PUT Request**

ESP32: handle\_subpattern\_update\_put\_request

JavaScript: updateLoadedSubpattern()

- idx -> loaded\_pattern.subpattern[subpattern\_num].idx
- bright -> loaded\_pattern.subpattern[subpattern\_num].brightness
- smooth -> loaded\_pattern.subpattern[subpattern\_num].smoothing

Query: Subpattern ID

This API call updates data for a specified subpattern ID. The JavaScript API call can be used as below:

	updateLoadedSubpattern(subpattern_num, data);

The function expects *data* to be a dictionary with the following fields, with individual elements set to their new value:

	const [data, setData] = useState({
		idx: 0,
		brightness: 255,
		smoothing: 0,
	});

---

**Loaded Pattern PUT Request**

ESP32: handle\_pattern\_update\_put\_request

JavaScript: updateLoadedPattern()

- subpattern_count -> loaded_pattern.subpattern_count
- alpha -> loaded_pattern.alpha
- noise -> loaded_pattern.noise_thresh
- mode -> loaded_pattern.mode

This API call updates data for the currently-running pattern. The JavaScript API call can be used as below:

	updateLoadedPattern(data);

The function expects *data* to be a dictionary with the following fields, with individual elements set to their new value:

	const [data, setData] = useState({
		subpattern_count: 1,
		alpha: 0,
		mode: 0,
		noise: 20
	});

---

**System Settings PUT Request**

ESP32: handle\_system\_settings\_put\_request

JavaScript: updateDeviceSettings();

- length -> config.length
- loop -> config.loop_ms
- debug -> config.debug_mode

This API call updates system settings of the microcontroller. The JavaScript API call can be used as below:

	updateDeviceSettings(data);

The function expects *data* to be a dictionary with the following fields, with individual elements set to their new value:

	const [data, setData] = useState({
		length: 60,
		loop: 40,
		debug: 0
	});

---

**Save to Slot PUT request**

ESP32: handle\_save\_to\_slot\_put\_request

JavaScript: saveToSlot()

This API call requests the microcontroller to save the currently-running pattern (and all of its subpatterns) to an NVS slot. JavaScript usage is seen below, with *slot* refering to the numbered slot to save over. Nanolux considers slot 0 to be the save slot loaded on power up.

	await saveToSlot(idx);

---

**Load Save Slot PUT request**

ESP32: handle\_load\_save\_slot\_put\_request

JavaScript: loadSaveSlot()

This API call requests the microcontroller to load the pattern saved in a particular NVS save slot to "active" status. Effectively, this means the object responsible for holding the currently-running pattern and subpatterns to the loaded object storing information for a different pattern and subpatterns. JavaScript usage is seen below:

	await loadSaveSlot(idx);
	window.location.reload(true);

The web app, upon requesting a load, refreshes the web page as an easy way to force all objects on the web app to quickly update.