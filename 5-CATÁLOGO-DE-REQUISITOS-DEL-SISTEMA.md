
<h2>Catálogo de requisitos del sistema – POS Web 3.0 para CAFÉ TRADICIÓN</h2>
<hr />
<h3>Alcance y criterios generales</h3>
<ul>
<li><strong>Contexto:</strong> Sistema POS con Web3 para gestión de pedidos, cobros, caja, fidelización, operación offline y escalabilidad multi-sucursal.</li>
<li><strong>Fuente primaria:</strong> Entrevista en Café Tradición y síntesis del Model Canvas.</li>
<li><strong>Formato de trazabilidad:</strong> IDs únicos (RF-XX, RNF-XX, INF-XX, CON-XX), prioridad y referencia a objetivos (OBJ-XX).</li>
<li><strong>Prioridad:</strong> Alta (A), Media (M), Baja (B).</li>
<li><strong>Criterio de aceptación general:</strong> Demo funcional y pruebas cronometradas con operación &lt;20 s por transacción clave; auditoría y respaldo diario comprobables.</li>
</ul>
<hr />
<h3>Requisitos funcionales</h3>

ID | Descripción breve | Rationale | Prioridad | Fuente | Objetivos
-- | -- | -- | -- | -- | --
RF-01 | Tomar pedidos en sitio, para recoger y a domicilio | Núcleo operativo | A | Entrevista | OBJ-01
RF-02 | Procesar pagos: efectivo, tarjeta, transferencia, wallets | Experiencia y liquidez | A | Entrevista/Canvas | OBJ-06
RF-03 | Control de caja y cortes diarios | Auditoría y conciliación | A | Entrevista | OBJ-03, OBJ-08
RF-04 | Fidelización: puntos y beneficios en smart contracts | Transparencia y lealtad | A | Canvas | OBJ-02
RF-05 | Reportes: ventas diarias y productos más vendidos | Decisiones operativas | A | Entrevista | OBJ-05
RF-06 | Roles y permisos (mesero, cajero, gerente, admin) | Seguridad operativa | A | Entrevista | OBJ-03, OBJ-07
RF-07 | Operación offline con sincronización segura | Continuidad del servicio | A | Entrevista | OBJ-04
RF-08 | Escalabilidad multi-sucursal y perfiles por sede | Crecimiento y franquicia | A | Entrevista | OBJ-07
RF-09 | Registrar peticiones especiales (extras) | Personalización | M | Entrevista | OBJ-01
RF-10 | Cálculo preciso de impuestos y descuentos | Reducción de errores | A | Entrevista | OBJ-08
RF-11 | Anclaje de hash de cortes y resúmenes en blockchain | Trazabilidad inmutable | M | Canvas | OBJ-03
RF-12 | Canje de puntos en caja (UX integrada) | Usabilidad de loyalty | A | Canvas | OBJ-02
RF-13 | Backups al cierre de jornada/sesión | Recuperación rápida | A | Entrevista | OBJ-03


<hr />
<h3>Criterios de aceptación por función clave</h3>
<ul>
<li><p><strong>Pedidos y cobros:</strong></p>
<ul>
<li><strong>Criterio:</strong> Registrar y cobrar en &lt;20 s con extras y descuentos.</li>
<li><strong>Prueba:</strong> Caso cronometrado con 10 operaciones consecutivas sin errores.</li>
</ul>
</li>
<li><p><strong>Caja y cortes:</strong></p>
<ul>
<li><strong>Criterio:</strong> Generar corte diario con conciliación y hash anclado.</li>
<li><strong>Prueba:</strong> Comparar totales vs transacciones; verificar hash on-chain.</li>
</ul>
</li>
<li><p><strong>Fidelización:</strong></p>
<ul>
<li><strong>Criterio:</strong> Acumular/canjear puntos en caja con confirmación on-chain.</li>
<li><strong>Prueba:</strong> Transacción de canje reflejada en smart contract; saldo actualizado.</li>
</ul>
</li>
<li><p><strong>Offline/sync:</strong></p>
<ul>
<li><strong>Criterio:</strong> Operar sin internet y sincronizar sin duplicados.</li>
<li><strong>Prueba:</strong> Escenario de desconexión de 2 h y posterior sincronización íntegra.</li>
</ul>
</li>
<li><p><strong>Seguridad y roles:</strong></p>
<ul>
<li><strong>Criterio:</strong> Acceso por rol; logs de acciones sensibles.</li>
<li><strong>Prueba:</strong> Intentos de acceso no autorizado bloqueados y registrados.</li>
</ul>
</li>
</ul>
<hr />
<h3>Alcance del MVP</h3>
<ul>
<li><strong>Incluye:</strong> RF-01, RF-02, RF-03, RF-05, RF-06, RF-07, RF-10, RF-12, RF-13; RNF-01, RNF-02, RNF-04, RNF-06, RNF-07.</li>
<li><strong>Excluye (fase 2):</strong> RF-08 (multi-sucursal completo), RF-11 (anclaje masivo), RNF-05 (escalabilidad extendida), RNF-08 (mantenibilidad avanzada).</li>
</ul>
<hr />
