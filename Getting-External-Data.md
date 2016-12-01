Using an API to get data from a source on the web.
Example: 

        public ActionResult GetData()
        {
            // get json data from website
            HttpWebRequest request = WebRequest.CreateHttp("http://forecast.weather.gov/MapClick.php?lat=42.335722&lon=-83.049944&FcstType=json");
            // process data for multiple web browsers
            request.UserAgent = @"User-Agent: Mozilla/5.0 (Windows NT 10.0; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/53.0.2785.116 Safari/537.36";
            // return data
            request.GetResponse();
            // cast response to HTTP
            HttpWebResponse response = (HttpWebResponse) request.GetResponse();
            // read the response
            StreamReader rd = new StreamReader(response.GetResponseStream());
            // reads all of the data
            ViewBag.ApiText = rd.ReadToEnd();
            return View("APIView");
        }

Tags: C#, ASP.NET, API