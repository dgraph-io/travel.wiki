## Introduction

Before the software can be run, you will need to create a Google Map Key for the Places and Javascript Map API. This guide will walk you through the process. Start by navigating to the [Get An API Key](https://developers.google.com/maps/documentation/embed/get-api-key) page on the Google developers website. The basic instructions are listed but this document will do its best to walk you through what to expect.

## Google Cloud Platform Console

The first step is to enter into the [Console](https://cloud.google.com/console/google/maps-apis/overview) which will require you to log into Google with an account. If you don't have an account there is an option to create one.

Once you login to your Google account, you will be brought to the Google Cloud Platform page for Google Maps.

**Figure 1**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure1.png)

You will see in figure 1 how the `ardan-starter-kit` is listed as a project. You may be asked to create a project first before you begin. With a project selected, the goal is to see the `Places API` and `Maps JavaScript API` are enabled.

## Enabling API's

Look to the left sidebar and find the `APIs` option and select that.

**Figure 2**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure2.png)

Figure 2 shows how I have the `Places API` and `Maps JavaScript API` enabled. To make this happen, locate the `Places API` in the list below and select it. From there you will be sent to a page asking you to enable the API. Select the big `Enable` button. Hitting the button will send you to the `Metrics` page. Go back to the sidebar and select `APIs` again. Repeat the process for the `Maps JavaScript API`.

## Credentials

Look to the left sidebar and find the `Credentials` option and select that.

**Figure 3**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure3.png)

Figure 3 shows how I have an API key and it is restricted to the two API's I want to use. Locate the `Credentials in APIs & Services` link at the top. 

**Figure 4**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure4.png)

Listing 4 shows how you now have an option to create a key. Select the [+ CREATE CREDENTIALS] at the top and choose `API Key`. That will create a key with no restrictions.

**Figure 5**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure5.png)

Listing 5 shows how you now have an API key with no restrictions. To place restrictions on the key, select the link associated with the new key.

**Figure 6**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure6.png)

Listing 6 shows how you now have the option to select the API's for this key. Select the two API's and hit `Save`. Now you have the key you need to run the software.

## Billing

There is a chance you will be asked to setup billing for your account. You can find billing in the top left hamburger menu.

**Figure 7**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure7.png)

Listing 7 shows you where to find the Billing option.

You get $200 of free credit a month for these API's but the system may ask you to provide a credit card to continue. :(
