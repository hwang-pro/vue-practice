# Vue 2 → Vue 3 마이그레이션 프로젝트

Vue 2 Options API 기반 코드를 Vue 3 Composition API (`<script setup>`)로 전환한 프로젝트입니다.

## 프로젝트 개요

- **목표**: Vue 2 Options API → Vue 3 Composition API (`<script setup>`) 전환
- **원칙**: 동일한 동작과 화면 유지 (리팩터링만 수행)
- **기술 스택**: Vue 3.2.13, TypeScript 4.5.5

## 주요 변경 사항

### 전환 내용
- ✅ 모든 컴포넌트를 Options API → Composition API (`<script setup>`)로 전환
- ✅ `data()`, `methods`, `computed`, `watch` → `ref()`, `computed()`, `watch()` 등으로 변경
- ✅ Props와 Emits에 TypeScript 타입 정의 추가
- ✅ 라이프사이클 훅 업데이트 (`beforeDestroy` → `beforeUnmount`, `destroyed` → `unmounted`)
- ✅ Provide/Inject를 함수 호출 방식으로 변경

### 전환된 컴포넌트
- **example1**: E-01, E-02, E-03
- **example2**: E-04
- **example3**: ParentComponent, ChildComponent
- **example4**: ParentComponent, ChildComponent1, ChildComponent2
- **example5**: E-07, E-08, E-09
- **example6**: E-10, E-11, E-12
- **App.vue**

## 주요 변경 패턴

```javascript
// Vue 2 → Vue 3
// data() → ref()
data() { return { message: "Hello" }; }
const message = ref("Hello");

// computed → computed()
computed: { fullName() { return this.firstName + " " + this.lastName; } }
const fullName = computed(() => firstName.value + " " + lastName.value);

// mounted → onMounted()
mounted() { console.log('mounted'); }
onMounted(() => { console.log('mounted'); });

// props → defineProps
props: { message: String }
defineProps<{ message: string; }>();

// $emit → defineEmits
this.$emit('event', payload);
const emit = defineEmits<{ (e: 'event', payload: string): void; }>();
emit('event', payload);
```

## 프로젝트 실행

```bash
# 설치
npm install

# 개발 서버 실행
npm run serve

# 빌드
npm run build

# 린트
npm run lint
```

## 동작 확인

모든 컴포넌트는 Vue 2 버전과 동일한 동작을 유지하며 Vue 3 Composition API로 전환되었습니다.

- ✅ 모든 컴포넌트 정상 렌더링
- ✅ 반응형 데이터 정상 작동
- ✅ 이벤트 핸들링 정상 작동
- ✅ Props/Emits 정상 작동
- ✅ Provide/Inject 정상 작동
- ✅ 라이프사이클 훅 정상 작동

## 스크린샷

### Example 1 - 기본 인스턴스 및 반응형
![E-01 Instance](docs/images/1.png)
*E-01-instance: 기본 Vue 인스턴스*

![E-02 Reactive](docs/images/2.png)
*E-02-reactive: 반응형 데이터와 computed 속성*

![E-03 Binding](docs/images/3.png)
*E-03-binding: 양방향 데이터 바인딩*

### Example 2 - 디렉티브
![E-04 Directives](docs/images/4.png)
*E-04-directives: Vue 디렉티브 사용 예제*

### Example 3 - 컴포넌트 통신
![Parent Child Component](docs/images/5.png)
*ParentComponent와 ChildComponent: Props와 Emits를 통한 컴포넌트 통신*

### Example 4 - Provide/Inject
![Provide Inject](docs/images/6.png)
*ParentComponent와 ChildComponent: Provide/Inject를 통한 데이터 공유*

### Example 5 - Composition API
![E-07 Options API](docs/images/7.png)
*E-07-Options-API: Options API에서 Composition API로 전환*

![E-08 Composition API](docs/images/8.png)
*E-08-composition-api: Composition API 사용 예제*

![E-09 Composition API2](docs/images/9.png)
*E-09-composition-API2: script setup 문법 사용*

### Example 6 - Ref와 Reactive
![E-10 Ref](docs/images/10.png)
*E-10-ref: ref를 사용한 반응형 데이터*

> **참고**: 이미지 파일(1.png ~ 10.png)을 `docs/images/` 폴더에 복사한 후 GitHub에 업로드하면 자동으로 표시됩니다.
