### 공 물리계수
| Ball               | Scale              | Mass               | Drag               | Angular Drag       | Collider           | Physics Material   |
| ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ |
| Bouncy Ball | 20 | 0.1 | 0 | 0.05 | Mesh Collider | Bouncy Physic Material |
| Bowling Ball | 30 | 10 | 0 | 0.05 | Mesh Collider | Heavy Physic Material |
| Rugby Ball | 20 | 0.5 | 0 | 0.0001 | Mesh Collider | Regular Physic Material |
| Sticky Ball | 20 | 0.5 | 0 | 0.05 | Mesh Collider | Sticky Physic Material |
| Hamster Ball(Lv.1) | 0.12 | 1 | 0 | 0.05 | Mesh Collider | Regular Physic Material |
| Hamster Ball(Lv.2) | 0.15 | 1 | 0 | 0.05 | Mesh Collider | Regular Physic Material |

### Physic Material
| Physic Material    | Dynamic Friction   | Static Friction    | Bounciness         | Friction Combine   | Bounce Combine     |
| ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ |
| Bouncy Physic Material | 0.1 | 0.3 | 0.8 | Minimum | Maximum |
| Ground Physic Material | 0.2 | 0.2 | 0.5 | Average | Average |
| Heavy Physic Material | 0.08 | 0.3 | 0.05 | Minimum | Average |
| Regular Physic Material | 0.08 | 0.3 | 0.6 | Average | Maximum |
| Sticky Physic Material | 1 | 1 | 0.6 | Maximum | Maximum |