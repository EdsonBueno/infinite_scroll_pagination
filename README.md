<p align="center">
	<img src="https://raw.githubusercontent.com/EdsonBueno/infinite_scroll_pagination/master/assets/logo.png" alt="Package Logo with Flutter Favorite Badge" />
</p>
<p align="center">
	<i>Chosen as a <a href="https://flutter.dev/docs/development/packages-and-plugins/favorites" rel="noopener" target="_blank">Flutter Favorite</a> by the Flutter Ecosystem Committee</i>
</p>
<p align="center">
	<a href="https://pub.dev/packages/infinite_scroll_pagination" rel="noopener" target="_blank"><img src="https://img.shields.io/pub/v/infinite_scroll_pagination.svg" alt="Pub.dev Badge"></a>
	<a href="https://github.com/EdsonBueno/infinite_scroll_pagination/actions" rel="noopener" target="_blank"><img src="https://github.com/EdsonBueno/infinite_scroll_pagination/workflows/build/badge.svg" alt="GitHub Build Badge"></a>
	<a href="https://coveralls.io/github/EdsonBueno/infinite_scroll_pagination?branch=master" rel="noopener" target="_blank"><img src="https://coveralls.io/repos/github/EdsonBueno/infinite_scroll_pagination/badge.svg?branch=master" alt="Code Coverage Badge"></a>
	<a href="https://gitter.im/infinite_scroll_pagination/community" rel="noopener" target="_blank"><img src="https://badges.gitter.im/infinite_scroll_pagination/community.svg" alt="Gitter Badge"></a>
	<a href="https://github.com/tenhobi/effective_dart" rel="noopener" target="_blank"><img src="https://img.shields.io/badge/style-effective_dart-40c4ff.svg" alt="Effective Dart Badge"></a>
	<a href="https://opensource.org/licenses/MIT" rel="noopener" target="_blank"><img src="https://img.shields.io/badge/license-MIT-purple.svg" alt="MIT License Badge"></a>
	<a href="https://github.com/EdsonBueno/infinite_scroll_pagination" rel="noopener" target="_blank"><img src="https://img.shields.io/badge/platform-flutter-ff69b4.svg" alt="Flutter Platform Badge"></a>
</p>

---

# Infinite Scroll Pagination

Load long lists one page at a time, as the user scrolls. This is also known as infinite scrolling pagination, endless scrolling, lazy loading, progressive loading or auto-pagination.

Designed to feel like part of the Flutter framework.

<p align="center">
	<img src="https://raw.githubusercontent.com/EdsonBueno/infinite_scroll_pagination/master/assets/demo.gif" width="270" alt="A photo app that loads more photos as the user scrolls, recovers from an error with a retry button and refreshes when pulled down" />
</p>

## What You Get

<p align="center">
	<img src="https://raw.githubusercontent.com/EdsonBueno/infinite_scroll_pagination/master/assets/api-diagram.png" width="743" alt="You don't have to build any of this: loading the first page, an error with a retry button, nothing found, loading the next page, an error that retries on tap and, optionally, the end of the list. No page loads twice, even when scrolling fast, and a refresh starts clean, without old items coming back. It fits the app you already have: any API, any state management, any layout and your own design. What you write: fetchPage to load a page and itemBuilder to draw one item." />
</p>

## Usage

Tell the controller how to load a page and which page comes next. The list then asks for more pages by itself as the user scrolls.

```dart
class ListViewScreen extends StatefulWidget {
  const ListViewScreen({super.key});

  @override
  State<ListViewScreen> createState() => _ListViewScreenState();
}

class _ListViewScreenState extends State<ListViewScreen> {
  late final _pagingController = PagingController<int, Photo>(
    // Pages are numbered 1, 2, 3... An empty page means there are no more.
    getNextPageKey: (state) =>
        state.lastPageIsEmpty ? null : state.nextIntPageKey,
    fetchPage: (pageKey) => RemoteApi.getPhotos(pageKey),
  );

  @override
  void dispose() {
    _pagingController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => PagingListener(
    controller: _pagingController,
    builder: (context, state, fetchNextPage) => PagedListView<int, Photo>(
      state: state,
      fetchNextPage: fetchNextPage,
      builderDelegate: PagedChildBuilderDelegate(
        itemBuilder: (context, item, index) => ImageListTile(item: item),
      ),
    ),
  );
}
```

## Already Using Bloc, Riverpod or setState?

Then you can skip the `PagingController`. Its job is to keep a `PagingState`, an object with the pages loaded so far and whether the next one is loading or has failed. You can keep that object with the rest of your app's state instead, and give it to the list together with a function that loads the next page. With Bloc, for example:

```dart
BlocBuilder<PhotoBloc, PagingState<int, Photo>>(
  builder: (context, state) => PagedListView<int, Photo>(
    state: state,
    fetchNextPage: () => context.read<PhotoBloc>().add(FetchNextPhotoPage()),
    builderDelegate: PagedChildBuilderDelegate(
      itemBuilder: (context, item, index) => ImageListTile(item: item),
    ),
  ),
);
```

The controller also makes sure that no page loads twice and that a refresh ignores requests that were still on their way. Without it, your own code takes care of that.

The cookbook has the complete code for [setState](https://pub.dev/packages/infinite_scroll_pagination/example#using-setstate) and [Bloc](https://pub.dev/packages/infinite_scroll_pagination/example#using-a-custom-state-management).

## More Examples

The [cookbook](https://pub.dev/packages/infinite_scroll_pagination/example) has short recipes for common needs, and the [example project](https://github.com/EdsonBueno/infinite_scroll_pagination/tree/master/example) is an app you can run.

There is also a [step-by-step tutorial](https://www.kodeco.com/14214369-infinite-scrolling-pagination-in-flutter) from 2020. Read it for the ideas, not to copy the code: the package has changed since then.

## Features

- **Your API**: You make the requests, so page numbers, offsets, cursors and [any other pagination strategy](https://nordicapis.com/everything-you-need-to-know-about-api-pagination/) work. Your function can return a `Future` or a plain list.

- **Your state management**: Use the included controller, or keep the state with [setState](https://flutter.dev/docs/development/data-and-backend/state-mgmt/options#setstate), [BLoC](https://flutter.dev/docs/development/data-and-backend/state-mgmt/options#bloc--rx) or anything else.

- **Your layout**: Choose from [lists](https://pub.dev/documentation/infinite_scroll_pagination/latest/infinite_scroll_pagination/PagedListView-class.html) (with or without separators), [grids](https://pub.dev/documentation/infinite_scroll_pagination/latest/infinite_scroll_pagination/PagedGridView-class.html), [masonry grids](https://pub.dev/documentation/infinite_scroll_pagination/latest/infinite_scroll_pagination/PagedMasonryGridView-class.html) (items of different heights, packed together), [aligned grids](https://pub.dev/documentation/infinite_scroll_pagination/latest/infinite_scroll_pagination/PagedAlignedGridView-class.html) (items of different heights, lined up in rows) and [page views](https://pub.dev/documentation/infinite_scroll_pagination/latest/infinite_scroll_pagination/PagedPageView-class.html). If none of them fits, [create your own](https://pub.dev/packages/infinite_scroll_pagination/example#custom-layout).

- **Your design**: Loading, error and empty states come with default widgets. [Replace any of them](https://pub.dev/packages/infinite_scroll_pagination/example#customizing-indicators) with your own.

- **Headers and search bars**: To make them scroll together with a list or grid, use its [sliver version](https://pub.dev/packages/infinite_scroll_pagination/example#precedingfollowing-items).

- **Refresh, search, filter and sort**: The cookbook shows how to add [pull-to-refresh](https://pub.dev/packages/infinite_scroll_pagination/example#pull-to-refresh) and [searching, filtering and sorting](https://pub.dev/packages/infinite_scroll_pagination/example#searchingfilteringsorting).

- **React to what happens**: [Listen to the controller](https://github.com/EdsonBueno/infinite_scroll_pagination/blob/master/example/lib/samples/list_view.dart) to show a message when a page fails, for example.

## Migration

If you are upgrading the package, please check the [migration guide](https://github.com/EdsonBueno/infinite_scroll_pagination/blob/master/MIGRATION.md) for instructions on how to update your code.
