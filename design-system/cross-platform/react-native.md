# React Native, JavaScript và Axios

React Native giúp phát triển giao diện và logic trên nhiều nền tảng bằng JavaScript hoặc TypeScript. Tuy nhiên, ứng dụng vẫn sử dụng những khả năng của iOS và Android thông qua các thành phần native. Bài này giới thiệu Props (dữ liệu input của component React), State, Hook, luồng gọi API (giao diện giao tiếp giữa các thành phần/hệ thống) và ranh giới với code Swift.

## Cách hoạt động

Khi người dùng đổi input, React state thay đổi và component render description mới. Network request qua Axios đi đến backend (máy chủ cung cấp dữ liệu và nghiệp vụ), dữ liệu quay lại state; native renderer cập nhật UI theo kiến trúc React Native. Gọi iOS SDK (bộ công cụ và thư viện phát triển) đặc thù qua native module, không giả định mọi Swift API đều có bản JS tương đương.

## Các khái niệm và cách sử dụng

React Native dùng JavaScript/TypeScript và React để dựng native UI. Component nhận props (input) và state (dữ liệu thay đổi); Hooks quản lý state/effect; Flexbox layout. JS thread (luồng thực thi) xử lý logic, UI native main thread; kiến trúc cũ Bridge, New Architecture dùng JSI/Fabric/TurboModules (tùy version dự án).

```javascript
import React, {useEffect, useState} from 'react';
import {Text} from 'react-native';
import axios from 'axios';

export default function Stores() {
  const [count, setCount] = useState(0);
  useEffect(() => {
    const controller = new AbortController();
    axios.get('https://example.com/stores', {signal: controller.signal})
      .then(response => setCount(response.data.length))
      .catch(error => {
        if (!axios.isCancel(error)) {
          // Update error state / safe logging.
        }
      });
    return () => controller.abort();
  }, []);
  return <Text>{count}</Text>;
}
```

### Kiến thức cần nắm

* ES6 const/let, closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài), destructuring, map/filter/reduce, Promise, async/await, try/catch; event loop microtask/task. State update có thể batched, dùng functional update khi phụ thuộc state trước.
* useEffect dependency và cleanup, useMemo/useCallback chỉ tối ưu khi cần, FlatList stable key/virtualization, tránh render nặng.
* Axios instance baseURL, timeout, interceptor (thành phần can thiệp đường đi request/response), cancellation (yêu cầu hủy tác vụ), 401 refresh single-flight (nhiều caller cùng chờ một tác vụ), error.response vs error.request; environment dev/staging/prod qua build config, không nhúng secret.
* Native module/bridge tùy architecture; iOS permissions/APNs (Apple Push Notification service), foreground/background (đang ở hậu cảnh) handling, location permission. Nearby notification có thể backend geofence (vùng địa lý để theo dõi ra/vào) hoặc local location trigger; CV không ghi library.
* Debug JS/native crash, Metro bundler, Xcode schemes, staging QA. Kiểm tra package/version, không giả định New Architecture đã dùng.

**Liên hệ:** Karaoke – Utaya: maintenance, staging, location-based push, JavaScript/Axios/React Native.

## React Native chuyên sâu

### Kiến trúc và render

React component render từ props/state, reconciliation theo identity/key. JS logic chạy trên JS runtime; native UI render qua platform. Legacy architecture bridge serialize messages, New Architecture dùng JSI/Fabric/TurboModules theo version. Không đồng nhất mọi app với New Architecture; kiểm tra package/react-native version, Hermes và native module support.

| Native iOS | React Native |
| --- | --- |
| UIViewController/SwiftUI View | React component |
| Auto Layout/SwiftUI layout | Flexbox (Yoga) |
| UITableView/UICollectionView | FlatList/SectionList |
| async/await Swift | Promise/async-await JS |
| URLSession/Alamofire | fetch/Axios |
| Native delegate | Props/callback/event/native module |

State immutable update, không mutate array/object trực tiếp. useEffect dependency đúng, cleanup khi unmount/query đổi; useMemo/useCallback chỉ khi profiling cần. FlatList keyExtractor stable ID, virtualization, getItemLayout nếu size fixed, tránh nested list cùng hướng.

### Axios instance và API state

```javascript
import axios from 'axios';

export const api = axios.create({
  baseURL: 'https://example.com/api',
  timeout: 10000,
});

export async function loadStores(signal) {
  const response = await api.get('/stores', {signal});
  if (!Array.isArray(response.data)) {
    throw new Error('Invalid response');
  }
  return response.data;
}
```

Request interceptor gắn token lấy từ secure storage/session, response interceptor map 401/403/5xx. Refresh single-flight, replay một lần, không gọi refresh bằng interceptor lặp. AbortController cancel khi component unmount/query đổi; phân biệt canceled, no response, HTTP status và schema error. Không lưu token trong AsyncStorage plaintext; dùng Keychain/secure storage library phù hợp.

```jsx
import React, {useEffect, useState} from 'react';
import {FlatList, Text, ActivityIndicator, Button} from 'react-native';
import {loadStores} from './api';

export function StoreList() {
  const [state, setState] = useState({kind: 'loading', items: []});
  const [reload, setReload] = useState(0);

  useEffect(() => {
    const controller = new AbortController();
    let active = true;
    setState({kind: 'loading', items: []});
    loadStores(controller.signal)
      .then(items => {
        if (active) setState({kind: 'loaded', items});
      })
      .catch(() => {
        if (active && !controller.signal.aborted) {
          setState({kind: 'error', items: []});
        }
      });
    return () => {
      active = false;
      controller.abort();
    };
  }, [reload]);

  if (state.kind === 'loading') return <ActivityIndicator />;
  if (state.kind === 'error') {
    return <Button title="Retry" onPress={() => setReload(n => n + 1)} />;
  }
  return <FlatList data={state.items}
    keyExtractor={item => String(item.id)}
    renderItem={({item}) => <Text>{item.name}</Text>}
    ListEmptyComponent={<Text>No stores</Text>} />;
}
```

Endpoint illustrative; production validate item schema, pagination, retry/error message. active flag tránh phản hồi cũ không còn phù hợp ngay cả cancellation không dừng server. Stable key theo store ID. Props read-only; state update functional khi phụ thuộc previous value.

### Native integration và environment

iOS permissions, APNs device token, location manager, foreground/background event qua native module/library. Không giả định push SDK; configure signing/APNs environment theo scheme. Dev/staging/prod baseURL và bundle ID riêng nếu cần; .env public config không giữ secret. Metro bundler debug JS, Xcode native crash, source maps/dSYM đúng build; profile JS thread/native main thread. Native SDK version compatibility với React Native architecture.

## State và lifecycle ở ranh giới JavaScript/native

React component mô tả UI theo props/state; effect đồng bộ side effect với dependency. React Native có JS runtime và native rendering/modules theo kiến trúc/version; JS thread bị block có thể làm action/render logic trễ, không phải mọi animation cùng chịu một bottleneck. Native iOS capability như Keychain, IAP, VPN vẫn cần đúng platform quy ước.

## Kiểm tra kiến thức

### 1. Props vs State?

Props là input từ parent; component không trực tiếp mutate props. State là dữ liệu do component owner quản lý, cập nhật bằng cơ chế React để trigger rendering. Nếu nhiều component cần favorite state, lift state hoặc store phù hợp; không tạo bản sao local từ props rồi kỳ vọng tự đồng bộ.

### 2. useEffect dependency bỏ trống khi query thay đổi?

Effect với dependency array rỗng thường chạy theo mount lifecycle (dev Strict Mode có thể kiểm tra setup/cleanup thêm), không chạy lại mỗi query. Nếu effect dùng query, khai báo dependencies phù hợp và cleanup cancel/ignore response cũ. Không dùng [] chỉ để tránh lặp mà tạo stale closure.

### 3. Axios 401 nhiều request refresh thế nào?

Interceptor thêm token theo session; nếu access expired, các request chờ cùng refresh promise, cập nhật token rồi replay có giới hạn. Refresh endpoint không đi qua retry loop; logout/account change invalidate generation. Backend mới xác định refresh hợp lệ và authorization.

### Câu hỏi ôn tập bổ sung

**useEffect chạy khi nào?**

Sau render commit, dependency đổi và cleanup trước rerun/unmount; development Strict Mode có thể chạy thêm setup/cleanup.

**Axios interceptor để làm gì?**

Gắn token, normalize error, refresh/retry có giới hạn; tránh infinite 401 loop.

**useEffect vs lifecycle VC?**

Effect đồng bộ side effect theo dependency, cleanup trước rerun/unmount; không ánh xạ một-một viewDidLoad.

**FlatList lag?**

Stable keys, virtualization, image cache/downsample, giảm expensive rerender; đo JS/native.

**React Native bridge vs JSI/Fabric/TurboModules?**

Legacy bridge serialize async messages; New Architecture dùng JSI/native integration và Fabric renderer/TurboModules tùy version. Không giả định mọi app đã migrate.

**JS thread bị block ảnh hưởng gì?**

Event handling/render scheduling lag, native animation có thể khác; profile JS/native, tránh expensive computation trong render.

## Bài thực hành

- Store list loading/empty/error/pagination, Axios cancel, test staging config và quyền bị từ chối.
- Tạo list fetch qua Axios, thể hiện loading/error/cancellation và nêu điểm cần Swift native code.

**Đề cương phần:** [Phần 12. Mở rộng: Cross-platform](README.md)

**Bài trước:** [Mở rộng: Cross-platform](README.md)

**Bài tiếp theo:** [Microsoft Power Apps và Power Fx](power-apps.md)
