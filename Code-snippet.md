## Observer function: 

This code snippet is useful if you need to add js code after a request where you refresh some part of HTML code.

Without this observer code, the only solution would be to refresh the page, which would be counterproductive. 

**This is the code that is placed when the page is loaded**
```
jQuery('.faq .fwpl-result').off('click').on('click', function () {
			if (jQuery(this).find('.fwpl-item:last-child').hasClass('show-content')) {
				jQuery(this).find('.fwpl-item:last-child').removeClass('show-content');
				jQuery(this).find('.elementor-accordion-icon-opened').removeClass('show');
				jQuery(this).find('.elementor-accordion-icon-closed').removeClass('hide');
			} else {
				jQuery(this).find('.fwpl-item:last-child').addClass('show-content');
				jQuery(this).find('.elementor-accordion-icon-closed').addClass('hide');
				jQuery(this).find('.elementor-accordion-icon-opened').addClass('show');
			}
		});
```


**This one is the observer**

Here we assign again the preview code 

```
	function asignarEventoClick() {
		jQuery('.faq .fwpl-result').off('click').on('click', function () {
			if (jQuery(this).find('.fwpl-item:last-child').hasClass('show-content')) {
				jQuery(this).find('.fwpl-item:last-child').removeClass('show-content');
				jQuery(this).find('.elementor-accordion-icon-opened').removeClass('show');
				jQuery(this).find('.elementor-accordion-icon-closed').removeClass('hide');
			} else {
				jQuery(this).find('.fwpl-item:last-child').addClass('show-content');
				jQuery(this).find('.elementor-accordion-icon-closed').addClass('hide');
				jQuery(this).find('.elementor-accordion-icon-opened').addClass('show');
			}
		});
	}


	function observarCambios() {
		var elementoObservado = document.querySelector('.facetwp-template');
		var observador = new MutationObserver(function (mutations) {
			mutations.forEach(function (mutation) {
				if (mutation.type === 'childList') {
					asignarEventoClick();
				}
			});
		});

		var opcionesObservador = { childList: true };
		observador.observe(elementoObservado, opcionesObservador);
	}

	// Iniciar la observación al cargar el documento
	observarCambios();
```

![Peek 2024-01-04 09-58](https://github.com/deanminik/js/assets/43184649/2f40db58-9295-4211-8195-b0f79824e8ac)
