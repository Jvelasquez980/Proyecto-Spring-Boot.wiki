# El comparador de componentes

Esta función permite, como su nombre lo indica, comparar componentes. Estas comparaciones principalmente se hace entre componentes de mismo tipo (CPU - CPU, GPU - GPU, etc). Pero no entre componentes diferentes porque no tendría sentido la comparación de los dispositivos. 

[proyecto](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto)/[src](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src)/[main](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main)/[java](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java)/[com](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com)/[topicos](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos)/[proyectospring](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos/proyectospring)/[services](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos/proyectospring/services)
/PCItemService.java

```java
public PCItem compareItems(Long itemId1, Long itemId2) {
    PCItem item1 = pcItemRepository.findById(itemId1)
            .orElseThrow(() -> new RuntimeException("Item 1 no encontrado"));
    PCItem item2 = pcItemRepository.findById(itemId2)
            .orElseThrow(() -> new RuntimeException("Item 2 no encontrado"));

    if (!item1.getCategory().equals(item2.getCategory())) {
        throw new RuntimeException("Los ítems deben ser de la misma categoría");
    }

    JsonNode performance1 = item1.getPerformance();
    JsonNode performance2 = item2.getPerformance();

    int score1 = evaluatePerformance(performance1, item1.getCategory());
    int score2 = evaluatePerformance(performance2, item2.getCategory());

    return score1 >= score2 ? item1 : item2;
}

private int evaluatePerformance(JsonNode performance, String category) {
    int score = 0;
    if (performance == null)
        return 0;

    if (category.equals("CPU")) {
        score += performance.get("rankPopularity").asInt(0);
        score += performance.get("costEfficiency").asInt(0);
        score += performance.get("energyEfficiency").asInt(0);
        score += performance.get("threads").asInt(0);
        score += performance.get("cores").asInt(0);
        score += performance.get("baseFrequency").asInt(0);
        score += performance.get("maxFrequency").asInt(0);
    } else if (category.equals("GPU")) {
        score += performance.get("rankPerformance").asInt(0);
        score += performance.get("rankPopularity").asInt(0);
        score += performance.get("costEfficiency").asInt(0);
        score += performance.get("energyEfficiency").asInt(0);
        score += performance.get("coreFrequency").asInt(0);
        score += performance.get("boostFrequency").asInt(0);
        score += performance.get("tdp").asInt(0);
    }
    return score;
}
```

# Añadir componentes
Esta función permite añadir componentes al programa. Esta funcionalidad solo se puede usar con el rol de administrador y esta protegida en <strong>SecurityConfig.java</strong>.

```java 

@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/register", "/login", "/css/**", "/js/**").permitAll()
            .requestMatchers("/items/new").hasRole("ADMIN") // <- Aquí
            .anyRequest().authenticated())
        .formLogin(form -> form
            .loginPage("/login")
            .loginProcessingUrl("/login")
            .successForwardUrl("/login-success")
            .permitAll())
        .logout(logout -> logout
            .logoutUrl("/logout")
            .logoutSuccessUrl("/logout-success")
            .permitAll())
        .exceptionHandling(exception -> exception
            .accessDeniedPage("/"))
        .sessionManagement(session -> session
            .maximumSessions(1) 
            .expiredUrl("/login?expired")
        );

    return http.build();
}
```
Este es el código donde se añade el componente al programa:
[Proyecto-Spring-Boot](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas)/[proyecto](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto)/[src](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src)/[main](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main)/[resources](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/resources)/[templates](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/resources/templates)/[items](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/resources/templates/items)
/item-form.html

# Añadir método de pago
Esta función permite que el usuario pueda añadir métodos de pago con los cuales podrá hacer compras de los diferentes componentes de los cuales este interesado. Funciona para agregar tarjetas de crédito o débito.

Este es el controlador de métodos de pago: [Proyecto-Spring-Boot](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas)/[proyecto](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto)/[src](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src)/[main](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main)/[java](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java)/[com](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com)/[topicos](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos)/[proyectospring](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos/proyectospring)/[controllers](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos/proyectospring/controllers)
/PayMethodController.java. Aquí hay un sistema de Crear, mostrar y borrar.

Aquí es donde se crea el método de pago:

```java
@GetMapping("/new")
public String showPayMethodForm(Model model) {
    model.addAttribute("payMethod", new PayMethod());
    return "payMethod/pay-method-form";
}
```
Y esta es la plantilla donde esta el formulario de creación del método de pago.
[Proyecto-Spring-Boot](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas)/[proyecto](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto)/[src](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src)/[main](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main)/[resources](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/resources)/[templates](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/resources/templates)/[payMethod](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/resources/templates/payMethod)
/pay-method-form.html

# Wishlist

La Wishlist es una función la cual se pueden agregar componentes a una lista que tiene una selección de componentes hechas por el usuarios que en algún futuro esté interesado en comprar. Aquí esta el controlador el cual permite añadir o remover un componente de la <strong>Wishlist</strong>.

[Proyecto-Spring-Boot](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas)/[proyecto](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto)/[src](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src)/[main](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main)/[java](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java)/[com](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com)/[topicos](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos)/[proyectospring](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos/proyectospring)/[controllers](https://github.com/Jvelasquez980/Proyecto-Spring-Boot/tree/dev-pruebas/proyecto/src/main/java/com/topicos/proyectospring/controllers)
/WishlistController.java
```java
@Controller
@RequestMapping("/wishlist")
public class WishlistController {
    @Autowired
    private WishlistService wishlistService;


    @GetMapping
    public String viewWishlist(HttpSession session, Model model) {
        Client client = (Client) session.getAttribute("client");
        Wishlist wishlist = wishlistService.getOrCreateWishlist(client);
        model.addAttribute("wishlist", wishlist);
        return "/wishlist/wishlist";
    }

    @PostMapping("/add/{itemId}")
    public String addToWishlist(HttpSession session, @PathVariable Long itemId, HttpServletRequest request) {
        Client client = (Client) session.getAttribute("client");

        if (client == null) {
            return "redirect:/login";
        }

        wishlistService.addItemToWishlist(client.getId(), itemId);

        String referer = request.getHeader("Referer");
        return "redirect:" + (referer != null ? referer : "/items");
    }


    @PostMapping("/remove/{itemId}")
    public String removeFromWishlist(HttpSession session, @PathVariable Long itemId) {
        Client client = (Client) session.getAttribute("client");
        wishlistService.removeItemFromWishlist(client.getId(), itemId);
        return "redirect:/wishlist";
    }
}
```
