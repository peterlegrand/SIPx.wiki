# Code areas  
[_Layout](https://github.com/peterlegrand/SIPx/blob/master/SIPx.MVC/Views/Shared/_Layout.cshtml)  
[MVC Partial controller](https://github.com/peterlegrand/SIPx/blob/master/SIPx.MVC/Controllers/PartialController.cs)  
[Partial LeftMenu View](https://github.com/peterlegrand/SIPx/blob/master/SIPx.MVC/Views/Partial/LeftMenu.cshtml)  
  
[API Partial controller](https://github.com/peterlegrand/SIPx/blob/master/SIPx.API/Controllers/PartialController.cs)  
[Partial model](https://github.com/peterlegrand/SIPx/blob/master/SIPx.Shared/Models/Partial/PartialLeftUserMenu.cs)  
# Issue  
When I load something with Javascript, the controls on this area that are Syncfusion controls don't show as Syncfusion controls.  
# Description  
In the front end in the _Layout it has the following code:
(Background Asp.NET core MVC knowledge) a view is loaded with a _Layout. The view is inserted in the _Layout in the following tag. @RenderBody()

The following script is running in the _Layout.
`        <script>
            $(document).ready(function () {

                $("#Menu").load("/Partial/LeftMenu");
                //$("#TopMenu").load("/Partial/TopMenu");

            });
        </script>`

In that _Layout there is a tag:  
`<div id="Menu"></div>`  

The Javascript calls the MVC controller on Action "LeftMenu"  
  
`        public async Task<IActionResult> LeftMenu()
        {
            var token = HttpContext.Session.GetString("Token");if(token == null){ return RedirectToAction("Login","FrontAuth");}
            var response = await _client.GetProtectedAsync<List<PartialLeftUserMenu>>($"{_configuration["APIUrl"]}api/Partial/LeftMenu/", token);
           // ViewBag.AllStuff = await _loadViewBagModel.ViewBagLoad(this.ControllerContext.RouteData.Values["controller"].ToString(), this.ControllerContext.RouteData.Values["action"].ToString(), token, _hostingEnv.EnvironmentName, _configuration, false, 0, "");
            ViewBag.Env = _hostingEnv.EnvironmentName;
            return PartialView(response);
            
        }`

This will call the API. All of this is working fine. 
The view will be inserted [Partial LeftMenu View](https://github.com/peterlegrand/SIPx/blob/master/SIPx.MVC/Views/Partial/LeftMenu.cshtml)  

# Problem  
The components of the partial load are not showing correctly. They should show Syncfusion components but it doesn't. See image below:  
![java](https://user-images.githubusercontent.com/29529851/107139669-9189eb80-694f-11eb-928d-24533c894afc.png)

Besides textboxes, we would also want to have dropdowns in this area which thus would not work either.
