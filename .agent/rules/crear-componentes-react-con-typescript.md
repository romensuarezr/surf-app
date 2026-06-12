---
trigger: always_on
---

# GUIDELINES: React 19 + TypeScript + Next.js 15 + FastAPI (2025)
## Producción-Ready. Listo para Copiar.

***

## 🎯 PRINCIPIOS FUNDAMENTALES

1. **Server Components por defecto** — solo 'use client' cuando necesites hooks o interactividad
2. **TypeScript strict mode** — nunca `any`, siempre tipos explícitos
3. **Async/await en FastAPI** — no bloques el event loop
4. **Feature-based structure** — organiza por dominio, no por tipo de archivo

***

## 🚀 FRONTEND: Next.js 15 + React 19 + TypeScript

### 1️⃣ Server Components (Predeterminado)

```typescript
// ✅ app/dashboard/page.tsx (Server Component - DEFAULT)
import { fetchSpots } from '@/features/dashboard/actions';
import { SpotList } from '@/features/dashboard/components/SpotList';

export default async function DashboardPage() {
  // ✅ Fetch datos directamente (seguro: no expone API keys)
  const spots = await fetchSpots();
  
  return (
    <main>
      <h1>Dashboard</h1>
      <SpotList initialSpots={spots} />
    </main>
  );
}
```

### 2️⃣ Client Components (Solo cuando sea necesario)

```typescript
// ✅ features/dashboard/components/SpotList.tsx (Client Component)
'use client';

import { useState } from 'react';
import { SpotCard } from './SpotCard';

interface Props {
  initialSpots: Spot[];
}

export function SpotList({ initialSpots }: Props) {
  const [filter, setFilter] = useState('');
  
  const filtered = initialSpots.filter(spot =>
    spot.name.toLowerCase().includes(filter.toLowerCase())
  );
  
  return (
    <div>
      <input
        type="text"
        placeholder="Filter spots..."
        value={filter}
        onChange={(e) => setFilter(e.target.value)}
      />
      <div className="grid gap-4">
        {filtered.map(spot => (
          <SpotCard key={spot.id} spot={spot} />
        ))}
      </div>
    </div>
  );
}
```

### 3️⃣ TypeScript: Discriminated Unions (NO débil tipado)

```typescript
// ✅ Tipos tipados explícitamente
interface BaseCardProps {
  title: string;
  children: React.ReactNode;
}

type PrimaryCardProps = BaseCardProps & {
  variant: 'primary';
  primaryColor: string; // Requerido SOLO si variant='primary'
};

type SecondaryCardProps = BaseCardProps & {
  variant: 'secondary';
  secondaryColor?: string;
};

type CardProps = PrimaryCardProps | SecondaryCardProps;

export function Card(props: CardProps) {
  if (props.variant === 'primary') {
    // ✅ TypeScript sabe que primaryColor existe
    return (
      <div style={{ color: props.primaryColor }}>
        {props.title}
        {props.children}
      </div>
    );
  }
  
  return (
    <div>
      {props.title}
      {props.children}
    </div>
  );
}
```

### 4️⃣ React 19: useActionState (Formularios)

```typescript
// ✅ features/spots/actions/spot-actions.ts (Server Action)
'use server';

import { revalidatePath } from 'next/cache';
import { createSpotAPI } from '@/lib/api';

export interface CreateSpotResult {
  success: boolean;
  error?: string;
  data?: Spot;
}

export async function createSpot(
  _: CreateSpotResult | null,
  formData: FormData
): Promise<CreateSpotResult> {
  try {
    const name = formData.get('name')?.toString();
    const latitude = parseFloat(formData.get('latitude')?.toString() || '');
    const longitude = parseFloat(formData.get('longitude')?.toString() || '');
    
    if (!name || !latitude || !longitude) {
      return { success: false, error: 'Missing required fields' };
    }
    
    // Llamada al backend (segura: API key en env)
    const spot = await createSpotAPI({ name, latitude, longitude });
    
    revalidatePath('/dashboard');
    return { success: true, data: spot };
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error.message : 'Unknown error'
    };
  }
}

// ✅ features/spots/components/AddSpotForm.tsx (Client Component)
'use client';

import { useActionState } from 'react';
import { createSpot } from '../actions/spot-actions';

export function AddSpotForm() {
  const [state, formAction, isPending] = useActionState(createSpot, null);
  
  return (
    <form action={formAction} className="space-y-4">
      <div>
        <label htmlFor="name" className="block text-sm font-medium">
          Spot Name
        </label>
        <input
          id="name"
          name="name"
          type="text"
          required
          className="w-full px-3 py-2 border rounded-md"
          disabled={isPending}
        />
      </div>
      
      <div className="grid grid-cols-2 gap-4">
        <div>
          <label htmlFor="latitude" className="block text-sm font-medium">
            Latitude
          </label>
          <input
            id="latitude"
            name="latitude"
            type="number"
            step="0.0001"
            required
            className="w-full px-3 py-2 border rounded-md"
            disabled={isPending}
          />
        </div>
        
        <div>
          <label htmlFor="longitude" className="block text-sm font-medium">
            Longitude
          </label>
          <input
            id="longitude"
            name="longitude"
            type="number"
            step="0.0001"
            required
            className="w-full px-3 py-2 border rounded-md"
            disabled={isPending}
          />
        </div>
      </div>
      
      <button
        type="submit"
        disabled={isPending}
        className="w-full px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 disabled:opacity-50"
      >
        {isPending ? 'Adding...' : 'Add Spot'}
      </button>
      
      {state?.error && (
        <div className="p-3 bg-red-100 text-red-700 rounded-md">
          {state.error}
        </div>
      )}
    </form>
  );
}
```

### 5️⃣ React 19: useOptimistic (UI Instantánea)

```typescript
// ✅ features/spots/components/SpotCard.tsx
'use client';

import { useOptimistic } from 'react';
import { deleteSpot } from '../actions/spot-actions';

interface Props {
  spot: Spot;
}

export function SpotCard({ spot }: Props) {
  const [optimisticSpots, removeOptimistic] = useOptimistic(
    [spot],
    (state: Spot[], spotId: string) =>
      state.filter(s => s.id !== spotId)
  );
  
  const handleDelete = async (spotId: string) => {
    removeOptimistic(spotId); // UI updates immediately
    await deleteSpot(spotId);
  };
  
  return (
    <div className="p-4 border rounded-lg">
      <h3 className="text-lg font-bold">{optimisticSpots[0]?.name}</h3>
      <p className="text-sm text-gray-600">
        Lat: {optimisticSpots[0]?.latitude}, Lon: {optimisticSpots[0]?.longitude}
      </p>
      <button
        onClick={() => handleDelete(spot.id)}
        className="mt-2 px-3 py-1 bg-red-500 text-white rounded"
      >
        Delete
      </button>
    </div>
  );
}
```

### 6️⃣ Event Handler Typing (Común Error)

```typescript
// ❌ INCORRECTO
function Input({ onChange }: { onChange: Function }) {
  return <input onChange={onChange} />;
}

// ✅ CORRECTO
interface InputProps {
  onChange: (event: React.ChangeEvent<HTMLInputElement>) => void;
  onBlur?: (event: React.FocusEvent<HTMLInputElement>) => void;
  onKeyDown?: (event: React.KeyboardEvent<HTMLInputElement>) => void;
}

export function Input({ onChange, onBlur, onKeyDown }: InputProps) {
  return (
    <input
      onChange={onChange}
      onBlur={onBlur}
      onKeyDown={onKeyDown}
    />
  );
}
```

### 7️⃣ Custom Hooks con Type Safety

```typescript
// ✅ features/spots/hooks/useSpots.ts
'use client';

import { useState, useCallback } from 'react';
import { useSurfStore } from '@/lib/store';

export function useSpots() {
  const [isLoading, setIsLoading] = useState(false);
  const spots = useSurfStore(state => state.spots);
  
  const addSpot = useCallback(async (spot: SpotCreate) => {
    setIsLoading(true);
    try {
      // API call aquí
      const newSpot = await fetch('/api/v1/spots', {
        method: 'POST',
        body: JSON.stringify(spot)
      }).then(r => r.json());
      
      useSurfStore.setState(state => ({
        spots: [...state.spots, newSpot]
      }));
    } finally {
      setIsLoading(false);
    }
  }, []);
  
  return { spots, addSpot, isLoading };
}
```

### 8️⃣ State Management: Zustand

```typescript
// ✅ lib/store.ts
import { create } from 'zustand';

interface SurfStore {
  spots: Spot[];
  selectedSpotId: string | null;
  
  addSpot: (spot: Spot) => void;
  removeSpot: (spotId: string) => void;
  selectSpot: (spotId: string) => void;
}

export const useSurfStore = create<SurfStore>((set) => ({
  spots: [],
  selectedSpotId: null,
  
  addSpot: (spot) =>
    set(state => ({ spots: [...state.spots, spot] })),
  
  removeSpot: (spotId) =>
    set(state => ({
      spots: state.spots.filter(s => s.id !== spotId)
    })),
  
  selectSpot: (spotId) =>
    set({ selectedSpotId: spotId }),
}));
```

### 9️⃣ Accessibility

```typescript
// ✅ shared/components/AccessibleButton.tsx
import { forwardRef, useId } from 'react';

interface AccessibleButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant: 'primary' | 'secondary';
  isLoading?: boolean;
}

export const AccessibleButton = forwardRef<
  HTMLButtonElement,
  AccessibleButtonProps
>(({ variant, isLoading, children, ...props }, ref) => {
  const id = useId();
  
  return (
    <button
      ref={ref}
      id={id}
      className={`btn btn--${variant}`}
      aria-label={typeof children === 'string' ? children : 'Button'}
      aria-busy={isLoading}
      disabled={isLoading || props.disabled}
      {...props}
    >
      {children}
    </button>
  );
});

AccessibleButton.displayName = 'AccessibleButton';
```

### 🔟 Performance: Code Splitting

```typescript
// ✅ features/dashboard/page.tsx
import { lazy, Suspense } from 'react';

const HeavyForecastChart = lazy(() =>
  import('./components/ForecastChart').then(m => ({
    default: m.ForecastChart
  }))
);

export default async function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Suspense fallback={<div>Loading chart...</div>}>
        <HeavyForecastChart />
      </Suspense>
    </div>
  );
}
```

***

## 🐍 BACKEND: FastAPI + Python

### 1️⃣ Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                      # Entry point
│   ├── core/
│   │   ├── config.py               # Settings
│   │   └── security.py             # Auth, JWT
│   ├── api/
│   │   ├── v1/
│   │   │   ├── __init__.py
│   │   │   ├── router.py           # Main router
│   │   │   └── endpoints/
│   │   │       ├── spots.py        # GET/POST /spots
│   │   │       └── forecasts.py    # GET /forecasts/{spot_id}
│   │   └── deps.py                 # Shared dependencies
│   ├── db/
│   │   ├── base.py                 # SQLAlchemy setup
│   │   ├── session.py              # DB session factory
│   │   └── models/
│   │       └── spot.py             # ORM models
│   ├── schemas/
│   │   └── spot.py                 # Pydantic models (I/O)
│   ├── services/
│   │   ├── spot_service.py         # Business logic
│   │   └── forecast_service.py     # External API calls
│   └── utils/
│       └── cache.py                # Redis/in-memory cache
├── tests/
├── requirements.txt
└── .env.example
```

### 2️⃣ Config & Main

```python
# ✅ app/core/config.py
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    API_V1_STR: str = "/api/v1"
    PROJECT_NAME: str = "Surf Dashboard API"
    VERSION: str = "1.0.0"
    DEBUG: bool = False
    
    # Database
    DATABASE_URL: str = "postgresql+asyncpg://user:password@localhost/surf"
    
    # External APIs
    OPENMETEO_BASE_URL: str = "https://api.open-meteo.com/v1"
    NOAA_BASE_URL: str = "https://api.noaa.gov"
    
    class Config:
        env_file = ".env"

@lru_cache()
def get_settings() -> Settings:
    return Settings()

# ✅ app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.api.v1 import router
from app.core.confi