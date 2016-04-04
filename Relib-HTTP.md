Java HTTP Request mapping and routing module.

## Features
* Annotation based URL mapping
* Request parameter to bean conversion
* Response views
* Supports POJOs and JavaBeans

## Examples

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
