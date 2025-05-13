### All-in-One WP Migration
https://br.wordpress.org/plugins/all-in-one-wp-migration/

### WP Migrate DB – WordPress Migration Made Easy (backup sql)
https://br.wordpress.org/plugins/wp-migrate-db/

### Elementor
https://br.wordpress.org/plugins/elementor/

### Starter Templates – AI-Powered Templates for Elementor & Gutenberg
https://br.wordpress.org/plugins/astra-sites/

### Yoast SEO
https://br.wordpress.org/plugins/wordpress-seo/

### Smart Slider 3
https://br.wordpress.org/plugins/smart-slider-3/

### Contact Form 7
https://br.wordpress.org/plugins/contact-form-7/

#### Travando botão do form após 1º click

    <script type="text/javascript">
    //trava botão do form após 1º click e destrava após ter enviado e limpado os campos
    var disableSubmit = false;
    jQuery(function(){
        jQuery('input.wpcf7-submit[type="submit"]').click(function() {
            jQuery(':input[type="submit"]').attr('value',"Enviando...")
            if (disableSubmit == true) {
                return false;
            }
            disableSubmit = true;
            return true;
        })
    
        document.addEventListener( 'wpcf7submit', function( event ) {
            jQuery(':input[type="submit"]').attr('value',"Enviar")
            disableSubmit = false;
        }, false );
    });
    </script>



### Contactic
https://br.wordpress.org/plugins/contactic/


### Head, Footer and Post Injections
https://br.wordpress.org/plugins/header-footer/

### Hide My WP Ghost – Security Plugin
https://br.wordpress.org/plugins/hide-my-wp/

### Post SMTP
https://br.wordpress.org/plugins/post-smtp/

### Redirection
https://br.wordpress.org/plugins/redirection/

### CPT UI
https://br.wordpress.org/plugins/custom-post-type-ui/

### Advanced Custom Fields
https://wordpress.org/plugins/advanced-custom-fields/

### Sucuri Security
https://br.wordpress.org/plugins/sucuri-scanner/

### Anti-Malware Security and Brute-Force Firewall
https://br.wordpress.org/plugins/gotmls/

### All In One WP Security & Firewall
https://wordpress.org/plugins/all-in-one-wp-security-and-firewall/

### Really Simple SSL
https://br.wordpress.org/plugins/really-simple-ssl/

### Simple Custom CSS and JS
https://br.wordpress.org/plugins/custom-css-js/

### Coming Soon Page, Under Construction & Maintenance Mode by SeedProd
https://br.wordpress.org/plugins/coming-soon/

### Display Posts – Easy lists, grids, navigation, and more
https://br.wordpress.org/plugins/display-posts-shortcode/

### Google Captcha for form (reCaptcha da BestWebSoft)
https://br.wordpress.org/plugins/google-captcha/

### Login No Captcha reCAPTCHA (Google)
https://br.wordpress.org/plugins/login-recaptcha/

### WP 2FA – Two-factor Authentication for WordPress
https://wordpress.org/plugins/wp-2fa/

### Parallax Image
https://br.wordpress.org/plugins/parallax-image/

## Woocommerce

### WooCommerce
https://br.wordpress.org/plugins/woocommerce/

### ShortCodes
https://docs.woocommerce.com/document/woocommerce-shortcodes/
The [products] shortcode allows you to display products by post ID, SKU, categories, attributes, with support for pagination, random sorting, and product tags, replacing the need for multiples shortcodes such as  [featured_products], [sale_products], [best_selling_products], [recent_products], [product_attribute], and [top_rated_products], which are needed in versions of WooCommerce below 3.2. Review the examples below.

### WooCommerce AJAX Cart
https://br.wordpress.org/plugins/woocommerce-ajax-cart/

### Perfect Brands for WooCommerce
https://br.wordpress.org/plugins/perfect-woocommerce-brands/

### WPC Composite Products for WooCommerce
https://wordpress.org/plugins/wpc-composite-products/

### WPC Product Bundles for WooCommerce
https://wordpress.org/plugins/woo-product-bundle/

### WooCommerce Pagseguro
https://github.com/pagseguro/woocommerce/
https://github.com/pagseguro/woocommerce/raw/master/woocommerce-pagseguro-oficial.zip

### Claudio Sanches - PagSeguro for WooCommerce
https://br.wordpress.org/plugins/woocommerce-pagseguro/

### WooCommerce Iugu
https://wordpress.org/plugins/iugu-woocommerce/

### Woocommerce Paypal
https://wordpress.org/plugins/paypal-brasil-para-woocommerce/

### Woocommerce Cielo
https://github.com/silveiracamilo/woocommerce-cielo

### Woocommerce Braspag
https://br.wordpress.org/plugins/woo-checkout-braspag/

### Woocommerce Braintree
https://woocommerce.com/products/woocommerce-gateway-paypal-powered-by-braintree/

### Woocommerce Pagar.me
https://wordpress.org/plugins/woocommerce-pagarme/

### Woocommerce Wirecard
https://br.wordpress.org/plugins/woo-moip-official/

### Woocommerce Mercado Pago
https://br.wordpress.org/plugins/woocommerce-mercadopago/

### Facebook for WooCommerce
https://br.wordpress.org/plugins/facebook-for-woocommerce/

### Claudio Sanches - Correios for WooCommerce
https://br.wordpress.org/plugins/woocommerce-correios/

### Woocommerce JadLog frete
https://github.com/Jadlog/woocommerce

## Vue (Site static)

### GridSome 
https://gridsome.org/