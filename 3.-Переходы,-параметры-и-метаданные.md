# Переходы
Для совершения перехода к следующей странице нужно использовать метод `push`:
```typescript
import { push } from '@cteamdev/router';

push('/persik');
```

Чтобы вернуться назад, вызываем метод `back`:
```typescript
import { back } from '@cteamdev/router';

back();
```

Совмещением этих двух методов можно назвать метод `replace`, который делает переход к следующей странице и удаляет прошлую из истории переходов:
```typescript
import { replace } from '@cteamdev/router';

replace('/persik');
```

# Параметры
Параметры - это данные, которые хранятся в адресной строке. Передаются в методах `push` и `replace`:
```typescript
push('/persik?theme=light');
replace('/persik?theme=dark');
```
Стоит запомнить, что параметры - это всегда строка. Чтобы получить их, нужно вызвать хук `useParams`:
```tsx
type PersikParams = {
  theme?: 'light' | 'dark';
}

const Persik: FC<NavIdProps> = ({ nav }) => {
  const { theme } = useParams<PersikParams>();

  return (
    <Panel nav={nav}>
      <PanelHeader left={<PanelHeaderBack onClick={back} />}>Персик</PanelHeader>

      <Div>
        <img src={theme === 'light' ? '/persik.png' : '/persik_dark.png'} />
      </Div>

    </Panel>
  );
};
```

# Метаданные
Метаданные - это данные, которые передаются с одной панели к другой и хранятся в истории браузера. По-другому их можно назвать состоянием истории (historyState). Передаются в методах `push` и `replace` в аргументе `meta`:
```typescript
push('/persik', {
  url: '/persik_virus.png'
});
replace('/persik', {
  url: '/persik_traveler.png'
});
```
Метаданные - это всегда объект. Чтобы получить их, нужно вызвать хук `useMeta`:
```tsx
type PersikMeta = {
  url: string;
}

const Persik: FC<NavIdProps> = ({ nav }) => {
  const { url } = useMeta<PersikMeta>();

  return (
    <Panel nav={nav}>
      <PanelHeader left={<PanelHeaderBack onClick={back} />}>Персик</PanelHeader>

      <Div>
        <img src={url} />
      </Div>

    </Panel>
  );
};
```