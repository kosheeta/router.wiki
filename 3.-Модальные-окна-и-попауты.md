# Модальные окна
Чтобы использовать модальные окна, нужно импортировать компонент `ModalRoot` из роутера и использовать его вместо стандартного:
```tsx
import { ModalRoot } from '@cteamdev/router';

<SplitLayout
  modal={
    <ModalRoot>
      <MyModal nav="my" />
    </ModalRoot>
  }
></SplitLayout>
```
Как и в случае с панелями, компоненту, содержащему модальное окно, нужно передать свойство `nav` или `id`. Пример перехода к модальному окну:
```tsx
push('/?modal=my');
```

# Попауты
Роутер из коробки не поддерживает попауты (https://github.com/ItzNeviKat/router/issues/10). Для корректной навигации стоит использовать выбор активного попаута на основе параметров:
```tsx
function matchPopout(popout: string | null, elements: ReactElement[]) {
  return popout
    ? elements.find(({ props }) => getNavId(props) === popout)
    : null;
}

<SplitLayout
  popout={matchPopout(popout, [
    <ScreenSpinner id="screen-spinner" />,
    <MyPopout nav="my" />
  ])}
></SplitLayout>
```
Тогда переход к попауту:
```tsx
push('/?popout=my');
```
А для открытия `ScreenSpinner` можно использовать следующую функцию:
```typescript
const openScreenSpinner = async (): Promise<void> => {
  replace('/?popout=screen-spinner');

  const unblock = block(() => void 0);

  // Загрузка данных
  setTimeout(() => {
    // Разблокировка
    unblock();
    replace('/');
  }, 2000);
};
```
`setTimeout` здесь выступает в роли эмуляции загрузки данных.