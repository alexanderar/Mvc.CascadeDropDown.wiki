The main emphasis of version 2 of the helper is to allow greater control over dropdowns functionality.
This control could be achieved by setting up `options` parameter of the helper as could be seen int the following example:

    @using Mvc.CascadeDropDown
    
     <script>
        function beforeSend(json)
        { 
           return json;
        }

        function onComplete(data, error) {
            console.log("---onComplete---");       
        }

        function onSuccess(data) {
            //modify data that was received from serve
            data.push({ Text: "added Item", Value: "" });       
        }
        function onFailure(error) {
            console.log(error);
        }

    </script>

    //First simple dropdown 
    @Html.DropDownListFor(m=>m.SelectedCountry, Model.Countries,
    "Please select a Country", new {@class="form-control"})

    //Dropdown list for SelectedCity property that depends on selection of SelectedCountry property
    @Html.CascadingDropDownListFor( 
          expression: m => m.SelectedCity, 
          triggeredByProperty: m => m.SelectedCountry,  //Parent property that trigers dropdown data loading
          url: Url.Action("GetCities", "Home"),  //Url of action that returns dropdown data
          ajaxActionParamName: "country",   //Parameter name for the selected parent value that url action receives
          optionLabel: "Please select a City", // Option label
          disabledWhenParentNotSelected: true, //If true, disables dropdown until parrent dropdown selected
          htmlAttributes: new { @class = "form-control" }, //Html attributes
          options: new CascadeDropDownOptions //Advanced options
                                {
                                    BeforeSend = "beforeSend",
                                    HttpMethod = "post",
                                    OnCompleteGetData = "onComplete",
                                    OnFailureGetData = "onFailure",
                                    OnSuccessGetData = "onSuccess",
                                    EnableMinification = true
                                }) 


## CascadeDropDownOptions properties

* **_public string BeforeSend { get; set; }_** - Gets or sets the JavaScript function to call before data is sent to server. This function could be used to modify the data that is sent to server. Function gets as argument an object that is going to be sent to the server. By default this object will have single property with name specified in ajaxActionParamName and the value of parent dropdown. Function **has to** return an object that is going to be sent to server in order to fetch the data.

* **_public string HttpMethod { get; set; }_** - HTTP method that is used to send a request for dropdown data. **Allowed values are "GET"(default) or "POST"**. If any other value is provided HTTP method will be defaulted to "GET"

* **_public string OnCompleteGetData { get; set; }_** - Gets or sets the JavaScript function to call when get data request is completed (both in case of success and failure). One of the possible usages could be showing a spinner while the data is loaded (through BeforeSend event handler) and hiding it inside OnCompleteGetData handler which will be executed bot in case of success and failure.

* **_public string OnFailureGetData { get; set; }_** - Gets or sets the JavaScript function to call if get data request results with failure. The function receives the following parameters: responseText, responseStatus, statusText

* **_public string OnSuccessGetData { get; set; }_** - Gets or sets the JavaScript function to call after the data is successfully loaded. The function gets as an argument an array of objects that was received from the server. This function could be used to modify the loaded data before it is passed to fill the drop down. The format of the data should remain the same.

* **_public bool EnableMinification { get; set; }_** - Gets or sets the value that indicates whether generated JS should be minified(false by default). For each cascading dropdown the helper generates 2.91KB of javascript (without applying compression). By setting this option to true, the helper will minify the generated script in runtime(by using [WebMarkupMin](https://github.com/Taritsyn/WebMarkupMin) and [NUglify](https://github.com/xoofx/NUglify) libraries) which will reduce the size of the generated script to 1.25KB (about 58% less then non minified version). It takes about 1-2ms to perform the minification without heavily affecting CPU usage. When GZip or Deflate compression are used, there is no significant difference between minified and full versions of the script. Some possible use-cases for enabling minification could be multiple cascading dropdowns on the page or when the page could be generated once and cached (for example by using OutputCache)
