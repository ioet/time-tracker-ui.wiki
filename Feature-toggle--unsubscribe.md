To bypass the problem with **Id_token** in necessary create a var of type subscribe

```
  isEnableToggleSubscription: Subscription;
```

To detect if **isFeatureToggleActivated** you can do use this method
```
  isFeatureToggleActivated() {
    return this.featureManagerService.isToggleEnabledForUser('ui-list-technologies').pipe(
      map((enabled) => {
        return enabled === true ? true : false;
      })
    );
  }
```

And in the ngOnInit() you can do add the  **isFeatureToggleActivate** and assign the **isFeatureToggleActivate** in **isEnableToggleSubscription**

```
  ngOnInit(): void {
    this.isEnableToggleSubscription = this.isFeatureToggleActivated().subscribe((flag) => {
      this.isUserRoleToggleOn = flag;
      console.log('in subscription', this.isUserRoleToggleOn);
    });
```

To finish is important  unsubscribe the **isEnableToggleSubscription**
```
  ngOnDestroy() {
    this.isEnableToggleSubscription.unsubscribe();
  }
```
