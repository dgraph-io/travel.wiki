## Introduction

Before the software can be run, you will need to create a Google Key for the Places API and Javascript Map API. This guide will walk you through the process.

## Get An API Key

Start by navigating to the [Get An API Key](https://developers.google.com/maps/documentation/embed/get-api-key) page on the Google developers website. The basic instructions are listed.

## Google Cloud Platform Console

The first step is to enter into the [Console](https://cloud.google.com/console/google/maps-apis/overview) which will require you to log into Google with an account. If you don't have an account there is an option to create one.

Once you login your Google account, you will be brought to the Google Cloud Platform page for Google Maps.

**Figure 1**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure1.png)

Figure 1 shows what is expected when this process is complete.

The Enabled API's box should show the `Places API` and `Maps JavaScript API` are enabled.

## Enabling API's

Look to the left sidebar and find the `APIs` option and select that.

**Figure 2**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure2.png)

Figure 2 shows what is expected when this step is complete.

Locate the `Places API` in the list and select it. From there you will send to a page asking you to enable the api. Select the `Enable` button. Hitting the button will send you to the `Metrics` page. Go back to the sidebar and select `APIs` again. Repeat the process for the `Maps JavaScript API`.

## Credentials

Look to the left sidebar and find the `Credentials` option and select that.

**Figure 3**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure3.png)

Figure 2 shows what is expected when this step is complete. 

Locate the `Credentials in APIs & Services` link at the top. 

**Figure 4**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure4.png)

Listing 4 shows you what you will see. Select the [+ CREATE CREDENTIALS] at the top and choose `API Key`. That will create a key with no restrictions.

**Figure 5**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure5.png)

Listing 5 shows you what you will see. It's important to place restrictions on the key for the two api's you will be using. Select the link associated with the new key.

**Figure 6**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure6.png)

Listing 6 shows you what you will see. Now restrict the key to the two api's and hit `Save`. Now you have the key you need.

## Billing

There is a chance you will be asked to setup billing for your account. You can find billing in the top left hamburger menu.

**Figure 7**  
![](https://github.com/dgraph-io/travel/blob/master/wiki/gcp-figure7.png)

Listing 7 shows you where to find the Billing option.

You get $200 of free credit a month for these API's but the system may ask you to provide a credit card to continue. :(
