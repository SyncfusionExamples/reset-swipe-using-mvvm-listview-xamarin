# How to reset the Swipe using MVVM?

This example demonstrates how to reset the Swipe using MVVM in Xamarin.Forms ListView.

## Sample

```xaml

<sync:SfListView x:Name="listView" ItemsSource="{Binding InboxInfo}" ItemTemplate="{StaticResource ItemTemplate}" HeaderTemplate="{StaticResource HeaderTemplate}" AllowSwiping="True" SelectionMode="None" IsStickyHeader="True" SwipeOffset="120" SwipeThreshold="30" ItemSize="100" HeaderSize="50" >
    <sync:SfListView.RightSwipeTemplate>
        <DataTemplate x:Name="RightSwipeTemplate">
            <Grid BackgroundColor="#DC595F" HorizontalOptions="Fill" VerticalOptions="Fill">
                <Grid VerticalOptions="Center" HorizontalOptions="Center">
                    <ImageButton x:Name="imageButton" HeightRequest="35" WidthRequest="35" BackgroundColor="Transparent" Source="Favorites.png">
                        <ImageButton.Behaviors>
                            <local:EventToCommandBehavior Command="{Binding Path=BindingContext.SetFavoriteCommand, Source={x:Reference listView}}" EventName="Clicked" CommandParameter="{x:Reference listView}"/>
                        </ImageButton.Behaviors>
                    </ImageButton>
                </Grid>
            </Grid>
        </DataTemplate>
    </sync:SfListView.RightSwipeTemplate>
</sync:SfListView>
```

**[View document in Syncfusion Xamarin Knowledge base](https://www.syncfusion.com/kb/12276/how-to-reset-the-swipe-using-mvvm-in-xamarin-forms-listview-sflistview)**

## Requirements to run the demo

* [Visual Studio 2017](https://visualstudio.microsoft.com/downloads/) or [Visual Studio for Mac](https://visualstudio.microsoft.com/vs/mac/)
* Xamarin add-ons for Visual Studio (available via the Visual Studio installer).

## Troubleshooting

### Path too long exception

If you are facing path too long exception when building this example project, close Visual Studio and rename the repository to short and build the project.
           