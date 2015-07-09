# Make a grid editable

## Simple Edit

Create an edit action like this

```java
public class EditGridEntry extends ActionSupport {

	private String              oper;
	private String              id;
	private String              name;
	private String              country;
	private String              city;
	private double              creditLimit;

	@Actions({
		@Action(value = "/edit-grid-entry", results = {
			@Result(location = "simpleecho.jsp", name = "success"), @Result(location = "simpleecho.jsp", name = "input")
		})
	})
	public String execute() throws Exception {
		Customer customer;

		if (oper.equalsIgnoreCase("add")) {
			log.debug("Add Customer");
			customer = new Customer();
			customer.setName(name);
			customer.setCountry(country);
			customer.setCity(city);
			customer.setCreditLimit(creditLimit);

			CustomerDAO.save(customer);
		} else if (oper.equalsIgnoreCase("edit")) {
			log.debug("Edit Customer");

			customer = CustomerDAO.findById(Integer.parseInt(id));
			customer.setName(name);
			customer.setCountry(country);
			customer.setCity(city);
			customer.setCreditLimit(creditLimit);
			CustomerDAO.update(customer);
		} else if (oper.equalsIgnoreCase("del")) {
			customer = CustomerDAO.findById(Integer.parseInt(id));
			CustomerDAO.delete(customer);
		}
	}
}
```

Specify an edit url in your JSP

```html
<s:url var="editurl" action="edit-grid-entry"/>
```

And enable edit by setting following attributes in your JSP

```html
<sjg:grid ... editurl="%{editurl}" ...>
```

then define which column should be editable

```html
<sjg:gridColumn ...
	editable="true" 
	edittype="<type>" 
	editoptions="{<options>}"
	editrules="{<rules>}"
	... 
/>
```

See [[jqGrid Wiki|http://www.trirand.com/jqgridwiki/doku.php?id=wiki:common_rules]] for valid edit types, options and rules

### Example for edit options

```html
<sjg:gridColumn 
	name="country" 
	index="country" 
	title="Country" 
	editable="true" 
	edittype="select" 
	editoptions="{value:'France:France;USA:USA;Australia:Australia;Norway:Norway;Poland:Poland;Germany:Germany;Spain:Spain'}"
/>
```


### Example for edit rules

```html
<sjg:gridColumn 	
	name="creditLimit" 
	index="creditLimit" 
	title="Credit Limit" 
	editable="true" 
	editrules="{
		number: true, 
		required: true, 
		minValue : 100.0, 
		maxValue : 10000.0
	}" 
	formatter="currency" 
/>
```

## Inline editing

For inline editing set sj:grid attribute editinline to true.

```html
<sjg:grid ...
	editurl="%{editurl}"
	editinline="true"
	... 
/>
```

## Cell Edit

### Create an edit action

```java
public class EditCellEntry extends ActionSupport {

	private int              id;
	private double           creditLimit;

	@Actions( {
		@Action(value = "/edit-cell-entry", results = {
			@Result(location = "simpleecho.jsp", name = "success"), @Result(location = "simpleecho.jsp", name = "input")
		})
	})
	public String execute() throws Exception {

		Customer customer = CustomerDAO.findById(id);
		if(customer != null) {
			customer.setCreditLimit(creditLimit);
		}

		CustomerDAO.update(customer);

		return SUCCESS;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public double getCreditLimit() {
		return creditLimit;
	}

	public void setCreditLimit(double creditLimit) {
		this.creditLimit = creditLimit;
	}
}
```

### Enable Cell Edit in Grid

```html
<s:url var="editcellurl" action="edit-cell-entry"/> 
<sjg:grid 
	...
	cellEdit="true"
	cellurl="%{editcellurl}"
	...
>
```


### Set columns editable

```html
<sjg:gridColumn 	
	name="creditLimit" 
	index="creditLimit" 
	title="Credit Limit" 
	editable="true" 
	editrules="{
		number: true, 
		required: true, 
		minValue : 100.0, 
		maxValue : 10000.0
	}" 
	formatter="currency" 
	sortable="true"
/>
```
