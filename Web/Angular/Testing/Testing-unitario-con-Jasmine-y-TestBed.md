---
title: "Testing unitario con Jasmine y TestBed"
categoria: Angular
subcategoria: Testing
nivel: intermedio
fecha: 2026-06-03
tags: [angular, testing, jasmine, testbed, unit-test, spies, karma]
---

# Testing unitario con Jasmine y TestBed

## ¿Qué es?

Angular utiliza Jasmine como framework de testing por defecto (describe, it, expect) y TestBed como utilidad para configurar y crear componentes, servicios y dependencias en un entorno controlado de pruebas. TestBed permite simular el módulo o componente standalone, proveer dependencias mock y compilar componentes para ejecutar pruebas de integración unitaria de forma aislada.

La estructura de un test Angular sigue el patrón AAA: Arrange (configurar TestBed, crear el componente, inyectar dependencias), Act (ejecutar la acción a probar, como llamar un método o disparar un evento), Assert (verificar resultados con expectativas). Para componentes, se usa `TestBed.createComponent()` que retorna un `ComponentFixture`, permitiendo acceder a la instancia del componente (`fixture.componentInstance`) y al DOM renderizado (`fixture.nativeElement`).

El testing de servicios se enfoca en verificar la lógica de negocio, transformación de datos y llamadas HTTP usando spies. Jasmine provee `spyOn()` para espiar métodos existentes y `jasmine.createSpyObj()` para crear objetos mock completos. Para servicios HTTP, se usa `HttpTestingController` para simular peticiones y respuestas sin realizar llamadas reales a la red.

## Sintaxis

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MiComponente } from './mi-componente.component';

describe('MiComponente', () => {
  let component: MiComponente;
  let fixture: ComponentFixture<MiComponente>;

  // Arrange: configuración antes de cada test
  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [MiComponente] // standalone component
      // providers: [...] si hay dependencias
    }).compileComponents();

    fixture = TestBed.createComponent(MiComponente);
    component = fixture.componentInstance;
    fixture.detectChanges(); // Dispara ngOnInit y renderizado
  });

  // Test básico: el componente se crea correctamente
  it('debería crear el componente', () => {
    expect(component).toBeTruthy();
  });

  // Test de renderizado
  it('debería mostrar el título en el DOM', () => {
    component.titulo = 'Test Angular';
    fixture.detectChanges(); // Actualiza el template
    const compiled = fixture.nativeElement as HTMLElement;
    expect(compiled.querySelector('h2')?.textContent).toContain('Test Angular');
  });
});
```

## Ejemplo práctico

```typescript
// Test de servicio con dependencias mock
import { TestBed } from '@angular/core/testing';
import {
  HttpClientTestingModule,
  HttpTestingController
} from '@angular/common/http/testing';
import { ProductoService } from './producto.service';

describe('ProductoService', () => {
  let service: ProductoService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [ProductoService]
    });
    service = TestBed.inject(ProductoService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify(); // Verifica que no hay peticiones pendientes
  });

  it('debería obtener productos via GET', () => {
    const mockProductos = [
      { id: 1, nombre: 'Laptop' },
      { id: 2, nombre: 'Mouse' }
    ];

    service.getProductos().subscribe(productos => {
      expect(productos.length).toBe(2);
      expect(productos).toEqual(mockProductos);
    });

    const req = httpMock.expectOne('/api/productos');
    expect(req.request.method).toBe('GET');
    req.flush(mockProductos); // Simula la respuesta del servidor
  });

  it('debería manejar error 404', () => {
    service.getProducto(999).subscribe({
      error: (err) => {
        expect(err.message).toContain('No encontrado');
      }
    });

    const req = httpMock.expectOne('/api/productos/999');
    req.flush('Not found', { status: 404, statusText: 'Not Found' });
  });
});

// Test de componente con spies
describe('Componente con servicio', () => {
  let component: ListaComponent;
  let fixture: ComponentFixture<ListaComponent>;
  let mockService: jasmine.SpyObj<ProductoService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('ProductoService', ['getProductos']);
    mockService.getProductos.and.returnValue(of([
      { id: 1, nombre: 'Test' }
    ]));

    await TestBed.configureTestingModule({
      imports: [ListaComponent],
      providers: [
        { provide: ProductoService, useValue: mockService }
      ]
    }).compileComponents();
  });

  it('debería llamar al servicio en ngOnInit', () => {
    fixture = TestBed.createComponent(ListaComponent);
    fixture.detectChanges();
    expect(mockService.getProductos).toHaveBeenCalledTimes(1);
  });
});
```

## Errores comunes

- **Olvidar `fixture.detectChanges()`**: El template no se re-renderiza automáticamente después de cambiar una propiedad del componente. Llamar `detectChanges()` para aplicar cambios.
- **No llamar `httpMock.verify()` en `afterEach`**: Si una petición esperada no se realizó o hay requests no esperados, no se detectan sin `verify()`.
- **Usar imports reales en lugar de mock en tests unitarios**: Un test unitario debe aislar la unidad bajo prueba. Si se testea un componente, los servicios deben ser mocks. Si se testea un servicio, HttpClient debe ser mock.
- **No manejar código asíncrono con `async/await` o `fakeAsync/tick`**: Test que involucra Observables o Promises debe esperar la resolución antes de las expectativas.

## Recursos
- [Angular Docs — Testing](https://angular.dev/guide/testing)
- [Angular Docs — Component testing](https://angular.dev/guide/testing/components-basics)
