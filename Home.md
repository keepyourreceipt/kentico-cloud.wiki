- Who is building the admin / managing the data structure?
- Are there any special hosting requirements? Who is responsible for server maintenance?
- What exactly is the deliverable? Do we send over production ready files? Do we commit to a shared repo? Do we upload and deploy changes directly to the sever?
- What would the ongoing development process look like? Would we have a development site? Who is responsible for deploying new updates to production?
- Are you going to be writing to the API, or is this project read only?
- How is email delivery being handled? Do we submit forms to an API for delivery?
- Is the API goings be using authentication?
- Are you using localization? Are there other languages that you’re going to support?
- Do you need server-side rendering?
- In the wireframes / scope doc it mentions Yoast, why?
- What level of tracking are we looking for in Google Analytics, are we integrating event tracking for specific actions?
- How, if applicable, are taxonomies going to be used?
- In the wireframes it says that the phone number in the main menu varies by region, what are the rules for this functionality?
- How are parent / child relationships defined within the platform? For example, how are the breadcrumb links being managed on the data side?
- How is the email list being managed (mailchimp?)
- Author page in the wires includes number of visits? Are we writing to the API to update this metric? Is this really necessary?
- The wires include an embedded Go to Webinar form, we will likely want to use the API for this functionality so we can more easily manage the success state, and present the confirmation screen. We will need API credentials for this functionality.
- Hubspot form integration on the single webinar page: this feature may need to be tested before implemented. I'm not sure how HUB Spot tracks users / how we would hide the form if the user is "known" to HUB Spot. How are cookies managed for each video? Is it a one-and-done approach, or does the user have to signup (with HUB Spot) for each individual webinar?
- Interactive transcript: is this a feature of the Wistia player, or something that would need to be built from scratch?
- Become a partner and partner detail view are empty in the provided wires
- How are events managed (seen on the company overview wires)? Is this a third-party integration, of something managed on-site? 
- Career has a reference to k.com: is this something that we would be linking the user out to? Or is this an API integration to serve the form to the user?
- The wires include a look for the trial signup process: this currently appears to be on a different URL (app. sub-domain), what is the scope of work and deliverable for app. sub-domain wires?
- Technical requirements: I'm not sure what #3 under Customization is referring to: "social posts can be designated for relevant pages"
- If Disqus embed is being served via iframe, we may not have access to adjust styles: this will need additional review
- I saw the timeline, but I didn't see a breakdown of what constitutes a primary, secondary, or tertiary page. Is there a list of exactly what is required to go live when?


Content types:
1. Pages
1. Case studies
1. Resources (Webinar, Whitepaper, e-book, blog)
1. Authors (content authors)
1. Testimonials
1. Presenters / employees (for webinar landing pages)
1. Partners
1. White paper

Integrations
1. Kentico Cloud
1. Wistia for video hosting
1. HUB Spot for user tracking
1. Unknown for email management (sending / form submissions)
1. Unknown for email list management
1. Disqus for video comments



1:00pm. call with Shauna with questions for the demo.




