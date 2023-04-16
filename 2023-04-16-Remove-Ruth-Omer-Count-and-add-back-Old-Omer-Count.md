# Remove Ruth Omer Count and add back Old Omer-Count

- 2023-04-16 

# Deleted Code

## `SidebarButtons.razor`
- LivingMessiah.Web\Pages\Home\SidebarButtons.razor

```html
<RuthOmerCountButton /> 
```


## `RuthOmerCountButton.razor`
- LivingMessiah.Web\Pages\Home\RuthOmerCountButton.razor

```html
<div class="card border-danger text-center mb-3">
	<div class="card-header p-1 bg-danger">
		<h2><span class="card-title text-white mb-0">Ruth Omer Count</span></h2>
	</div>

	<div class="card-body">
		<p class="fs-4">
			Study the book of Ruth and learn Hebrew too.
		</p>
		<p class="fs-6">
			You must register your email to join in.
		</p>
	</div>

	<p>
		<a href="https://lp.constantcontactpages.com/cu/gmH6ec4"
			 class="btn-primary btn-lg" target="_blank">
			Click to Register <span class="fas fa-external-link-alt"></span>
		</a>
	</p>

	@*<img src="@Blobs.RuthOmerCount("ruth-omer-count-advert-QR.jpg")" alt="QR Code" class="img-fluid rounded my-1" />*@

	<div class="card-body">
		<a href="@LivingMessiah.Web.Links.RuthOmerCount.Index"
			 title="Ruth Omer Count Index"
			 class="btn btn-primary btn-sm  px-1">
			<b>Learn More</b> <i class="fas fa-caret-right"></i>
		</a>
	</div>

</div>

```

## `RuthOmerCountButton.razor`
- LivingMessiah.Web\Pages\Home\RuthOmerCountButton.razor

```html

## Links\Constants.cs
- LivingMessiah.Web\Links\Constants.cs

```csharp
public static class RuthOmerCount
{
	public const string Index = "/RuthOmerCount";
	public const string Title = "Ruth Omer Count";
	public const string Icon = "fas fa-list-ol"; 
	public const string Descr = "Ruth Omer Count";
}
```

## `RuthOmerCount.razor`
- LivingMessiah.Web\Pages\OtherPages\RuthOmerCount.razor

```html
@page "/RuthOmerCount"

@using Page = LivingMessiah.Web.Links.RuthOmerCount
<PageTitle>@Page.Title</PageTitle>

<div class="pb-2 mt-4 mb-2 border-bottom">
	<h2>@Page.Title</h2>
</div>

<div class="row">
	<div class="col-12 text-center">
		<h4 class="mt-5">To Register, click the button or scan the QR</h4>
	</div>
</div>

<div class="row">

	<div class="col-sm-6">
		<div class="card card-body text-center">
			<a href="https://lp.constantcontactpages.com/cu/gmH6ec4"
				 class="btn-primary btn-lg" target="_blank">
				Click to Register <span class="fas fa-external-link-alt"></span>
			</a>
		</div>
	</div>

	<div class="col-sm-6">
		<div class="card card-body">
			<img src="@Blobs.RuthOmerCount("ruth-omer-count-advert-QR.jpg")" alt="QR Code" class="img-fluid rounded my-1" />
		</div>
	</div>

</div>


<video width="320" height="240" controls>
  <source src='@Blobs.RuthOmerCount("ruth-omer-count-advert-video.mp4")'
     title="Video Description" type="video/mp4">
  Counting the Omer with Ruth
</video>

```

## `RuthOmerCount.razor.cs`
```csharp
namespace LivingMessiah.Web.Pages.OtherPages;

public partial class RuthOmerCount
{
}

```

# Screen Shots
## Before (Ruth Omer Count)
![Snag_14a6d840](https://user-images.githubusercontent.com/1078267/232336671-e257548a-0e05-48d0-9e14-1c37cbc8208f.png)

## After (Old Omer-Count)
![Snag_14a7e720](https://user-images.githubusercontent.com/1078267/232336719-77a28f51-6d4f-4eab-8301-919644012ae1.png)
