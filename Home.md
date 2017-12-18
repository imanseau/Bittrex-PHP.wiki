## Overview
Bittrex provides a simple and powerful REST API to allow you to programmatically perform nearly all actions you can from our web interface. Bittrex-PHP provides a simple PHP class for your project to enable it access to Bittrex servers.

Bittrex divides their API into three sections (as does Bittrex-PHP), Public: Public information available without an API key, Account: For managing your account and Market: For programmatic trading of cryptocurrencies.

## Installation
Download and save `bittrex.php` into your project folder and use `include('api/bittrex.php');` on your pages that will use Bittrex-PHP. Be sure to change the location of `bittrex.php` to the location you chose in your project.

## Public API Functions
* [getmarkets](https://github.com/imanseau/Bittrex-PHP/wiki/Public-Api#getmarkets): Used to get the open and available trading markets at Bittrex along with other metadata.
* [getcurrencies](https://github.com/imanseau/Bittrex-PHP/wiki/Public-Api#getcurrencies): Used to get all supported currencies at Bittrex along with other metadata.


