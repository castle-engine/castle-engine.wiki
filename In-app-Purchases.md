A step-by-step instruction how to implement _in-app purchases_ (for Android and iOS) using CGE [CastleInAppPurchases](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.html) unit and [TInAppPurchases](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html) class.

# Set up purchases in the stores (GooglePlay, AppStore)

You need to define the products you want sell in the 

- [Google Play Developer Console](https://developer.android.com/distribute/console/index.html) (for Android),
- [App Store Connect](https://appstoreconnect.apple.com/) (for iOS).

The internal names of products you define there will be then used with CGE API, like in methods [SetAvailableProducts](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#SetAvailableProducts) and [Product](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#Product).

# Use services

You need to add a "service" to include the necessary integration code  on Android and iOS. 

- For Android add the `google_in_app_purchases` service, see [[Android services]].

- For iOS add the `in_app_purchases` service, see [[iOS services]].

# Implement and use TGameInAppPurchases class

1. Make a descendant of `TInAppPurchases` class in your project, e.g. called `TGameInAppPurchases`:

    ```pascal
    TGameInAppPurchases = class(TInAppPurchases)
    protected
      procedure RefreshedPrices; override;
      procedure Owns(const AProduct: TInAppProduct); override;
    public
      constructor Create(AOwner: TComponent); override;
    end;
    ```

2. Create an instance of this class. Usually just in `TCastleApplication.OnInitialize`, like this:

    ```pascal
    InAppPurchases := TGameInAppPurchases.Create(Application);
    ```

3. Call [SetAvailableProducts](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#SetAvailableProducts).  Usually just from `TGameInAppPurchases.Create`.

    In the simplest case, the typical implementation of `TGameInAppPurchases` constructor may look like this:

    ```pascal
    constructor TGameInAppPurchases.Create(AOwner: TComponent);
    begin
      inherited;
      SetAvailableProducts(['xxx']);
      // DebugMockupBuying := true; // for debugging, to fake purchases
    end;
    ```

4. On iOS, you need to call manually [RefreshPurchases](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#RefreshPurchases) to refresh the prices for items. This asks user to login to the AppStore, so we require to do this explicitly.

    You can add it to `TGameInAppPurchases.Create` implementation, if you're OK with asking user to login to AppStore immediately when application starts. But often you can do this later (e.g. only once a shop window opens). So add somewhere a call:

    ```pascal
    InAppPurchases.RefreshPurchases;
    ```

    Note that, although it's really needed only on iOS, we advise to *not* surround it with `{$ifdef CASTLE_IOS}`. It is harmless on other platforms too, and this way you have one code for all platforms, and there are less chances that you make some iOS-specific error.

5. It is usually comfortable to define shortcuts for your in-app purchases products, like this:

    ```pascal
    function TGameInAppPurchases.Xxx: TInAppProduct;
    begin
      Result := Product('xxx');
    end;
    ```

    This way you can use `InAppPurchases.Xxx` instead of `InAppPurchases.Product('xxx')` later. This minimizes the chance of possible typos in the product name.

6. Override [RefreshedPrices](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#RefreshedPrices) virtual method, or wait for [OnRefreshedPrices](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#OnRefreshedPrices) event, to know the prices of your products (in user's local currency).

    Use these prices to update the UI of your game. Like this:

    ```pascal
    procedure TGameInAppPurchases.RefreshedPrices;
    begin
      inherited;
      if (StateBuyItems <> nil) and StateBuyItems.Active then
        StateBuyItems.UpdatePrices;
    end;

    // and in GameStateBuyItems unit you implement actual UI refreshing:

    procedure TStateBuyItems.UpdatePrices;
    begin
      MyLabel.Caption := 'Price of XXX: ' + InAppPurchases.Xxx.Price;
    end;

    // remember to also call UpdatePrices from TStateBuyItems.Start
    ```

7. Buy products by calling [Purchase](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#Purchase), like `InAppPurchases.Purchase(InAppPurchases.Xxx)`.

    - For non-consumable items (that user buys once, for lifetime, e.g. _"act 2 of the game"_, _"no ads"_, _"badge in user profile"_) override the [Owns](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#Owns) to react to user buying this item. Like this:

        ```pascal
        procedure TGameInAppPurchases.Owns(const AProduct: TInAppProduct);
        begin
          inherited;
          if AProduct = Xxx then
          begin
            UserConfig.SetValue('owns_xxx', true);
            UserConfig.Save;
            // update whatever is necessary, e.g. give user some reward, update the UI etc.
          end;
        end;
        ```

    -  For consumable items (that user can buy multiple times, like _"add 100 gold coins"_), override the [Owns](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#Owns) to react to user buying this item by calling [Consume](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#Consume).  Then override [SuccessfullyConsumed](https://castle-engine.io/apidoc-unstable/html/CastleInAppPurchases.TInAppPurchases.html#SuccessfullyConsumed) to react to this consumption:

        ```pascal
        procedure TGameInAppPurchases.Owns(const AProduct: TInAppProduct);
        begin
          inherited;
          if AProduct = Xxx then
            Consume(Xxx);
        end;

        procedure TGameInAppPurchases.SuccessfullyConsumed(const AProduct: TInAppProduct);
        begin
          inherited;
          Player.Gold := Player.Gold + 100;
          UserConfig.SetValue('gold', Player.Gold); // save the new gold value
          UserConfig.Save;
        end;
        ```

    Note that in both cases, we save the rewards from this purchase as soon as possible to `UserConfig`, and we save it to disk (so it is not lost if the application will be killed soon). This is especially important for saving rewards from consumable items, since, once you call `Consume`, you have only one change to react to `TGameInAppPurchases.SuccessfullyConsumed`. Once `TGameInAppPurchases.SuccessfullyConsumed` has been called, the store assumes you have given user the necessary reward. User has all the rights to expect the reward, as (s)he paid real money for it. So be sure that the code recording these rewards is reliable.

# Testing Notes

- In case of AppStore, note that they will "approve" your in-app purchase product only when reviewing the first application version. But you can test in the sandbox even unapproved in-app purchases. See

    - [App Store Connect docs](https://developer.apple.com/support/app-store-connect/)
    - [Create a sandbox tester account](https://help.apple.com/app-store-connect/#/dev8b997bee1)
    - [related stackoverflow post](https://stackoverflow.com/questions/17846662/in-app-purchase-and-apple-review)