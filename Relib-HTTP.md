Java HTTP Request mapping and routing module.

## Features
* Annotation based URL mapping
* Request parameter to bean conversion
* Supports POJOs and JavaBeans

## Example

```java
import javax.servlet.annotation.WebServlet;

import org.relib.http.HandleRequest;
import org.relib.http.Controller;
import org.relib.http.HttpMethod;
import org.relib.http.RequestBean;
import org.relib.http.View;

@WebServlet("/root/*")
public class RootController extends Controller {

	/**
	 * Load the root page.
	 * 
	 * @return view of the root page
	 */
	@HandleRequest(value = "/root", method = HttpMethod.GET)
	public View home() {
		return View.of("/WEB-INF/view/root.jsp").put("person", new Person());
	}

	/**
	 * Handles saving the root page.
	 * 
	 * @param person the person to save
	 * @return view of the root page containing the updated info or any errors
	 */
	@HandleRequest(value = "/root", method = HttpMethod.POST)
	public View post(@RequestBean Person person) {
		person.save();
		return View.of("/WEB-INF/view/root.jsp").put("person", person);
	}
}
```
###URL mapping
This module is built on top of Servlet technology. As such, a Servlet is required, either through web.xml configuration or through the more recent WebServlet annotation. It's recommended to use a wildcard mapping (e.g. /root/*) so that any nested paths will still resolve to the same Servlet.

Requests are processed via the RequestHandler class. You can manually create a new RequestHandler for your servlet or you can simply extend the Controller class. All that the Controller superclass does is delegate the various doGet/doPost methods to the RequestHandler.handleRequest(req, resp) method. Extending Controller is recommended, but not required.

todo: how do requests get resolved
todo: method type, media type, and accepts type

###Request parsing
todo:
Automatic parameters
path params
request params
request bean


###Returning a View
todo:
resolving a jsp
returning a redirect
