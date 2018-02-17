**obsolete : merged under OGX.Calendar**

# MobileActivityCalendar

>OGX.MobileActivityCalendar is a day by day calendar that supports unique and recurring activities.

## Instantiate

     let config = {
          container:_SELECTOR_,
     };
     let cal = new OGX.MobileActivityCalendar(config);

## Get/Set

     cal.setData(_OBJECT_);
     cal.setDate(_DATE_);
     cal.getDate();
     
## Edit

     cal.addBlock(_BLOCK_);
     cal.removeBlock(_BLOCK_);

## Listen

     cal.el.on(
          OGX.MobileActivityCalendar.SELECT |
          OGX.MobileActivityCalendar.DAY_CHANGE |
          OGX.MobileActivityCalendar.FIRST_DAY |
          OGX.MobileActivityCalendar.LAST_DAY |
          OGX.MobileActivityCalendar.RENDER , function(__event, __data){

      });

      cal.el.off(
          OGX.MobileActivityCalendar.SELECT |
          OGX.MobileActivityCalendar.DAY_CHANGE |
          OGX.MobileActivityCalendar.FIRST_DAY |
          OGX.MobileActivityCalendar.LAST_DAY |
          OGX.MobileActivityCalendar.RENDER
      );     

## Destroy

     cal.destroy();
