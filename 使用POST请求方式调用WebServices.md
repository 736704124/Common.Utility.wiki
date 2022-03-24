参考地址:https://www.cnblogs.com/lcawen/p/8581250.html	
	
//ConsoleApplication1.ChkshMobileService.ChkshMobileServiceSoapClient service = new ConsoleApplication1.ChkshMobileService.ChkshMobileServiceSoapClient();	
            //service.GetChksh("20002", "88888888888", "ADMIN", "PN01");	
            //service.GetServerDate();	
            byte[] bytes = new byte[1024];	
	//LoadingTest -> 函数名
            string str = "";	
            str += "<?xml version=\"1.0\" encoding=\"utf-8\"?>";	
            str += "<soap12:Envelope xmlns:xsi=\"http://www.w3.org/2001/XMLSchema-instance\" xmlns:xsd=\"http://www.w3.org/2001/XMLSchema\" xmlns:soap12=\"http://www.w3.org/2003/05/soap-envelope\">";	
            str += "  <soap12:Body>                                                                                                                                                                  ";	
            str += "    <LoadingTest xmlns=\"http://tempuri.org/\">                                                                                                                                   ";	
            str += "      <obj>                                                                                                                                                                      ";	
            str += "        <ID>12</ID>                                                                                                                                                      ";	
            str += "        <Name>Tome</Name>                                                                                                                                                    ";	
            str += "      </obj>                                                                                                                                                                     ";	
            str += "    </LoadingTest>                                                                                                                                                                ";	
            str += "  </soap12:Body>";	
            str += "</soap12:Envelope>";	
	
            //str = " { ID = 2000, NAME = 'OK' }";	
	
            bytes = Encoding.UTF8.GetBytes(str);	
	
            HttpWebRequest req = (HttpWebRequest)HttpWebRequest.Create("http://10.10.74.91/CHKFE/WebServices/ChkshMobileService.asmx");	
	
            req.Method = "POST";	
            req.Timeout = 6000;	
            //req.Headers.Add("SOAPAction", "http://10.10.74.91/CHKFE/WebServices/ChkshMobileService.asmx/SaveChksh");	
            req.ContentType = "application/soap+xml; charset=utf-8";	
            //req.ContentType = "application/x-www-form-urlencoded";	
            req.ContentLength = bytes.Length;	
            req.UserAgent = "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.2; SV1; .NET CLR 1.1.4322; .NET CLR 2.0.50727)";	
            //req.SendChunked = true;	
	
            Stream sr = req.GetRequestStream();	
	
            sr.Write(bytes, 0, bytes.Length);	
            sr.Close();	
	
            using (WebResponse wr = req.GetResponse())	
            {	
                Stream sw = wr.GetResponseStream();	
	
                StreamReader myStreamReader = new StreamReader(sw, Encoding.GetEncoding("UTF-8"));	
                string retString = myStreamReader.ReadToEnd();	
                myStreamReader.Close();	
                sw.Close();	
	
                //在这里对接收到的页面内容进行处理 	
                Console.WriteLine(retString);	
	
            }	
	
            Console.ReadKey();	
