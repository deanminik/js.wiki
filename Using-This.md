
![Peek 2024-06-07 11-43](https://github.com/deanminik/js/assets/43184649/a16631c4-2c73-4c8b-b453-0edd013d3d81)
The code is to affect the child that was clicked

```
<style>
.accordion_filtro-item.closed {
  position: relative;
  > img {
    position: absolute;
    right: 10px;
    top: 15px;
  }
}

.accordion_filtro-item.open {
  position: relative;
  img {
    position: absolute;
    right: 10px;
    top: 10px;
  }
}
</style>

<div class="accordion_filtro">
    <div class="accordion_filtro-item closed"><img src="https://www.conape.go.cr/wp-content/uploads/2024/06/minus.svg"
            alt="Minus icon">
        <div class="accordion_filtro-header">País</div>
        <div class="accordion_filtro-content accordion-content-country" style="display: none;">

        </div>
    </div>

    <div class="accordion_filtro-item closed"><img src="https://www.conape.go.cr/wp-content/uploads/2024/06/minus.svg"
            alt="Minus icon">
        <div class="accordion_filtro-header">Centro Académico</div>
        <div class="accordion_filtro-content accordion-content-study-center" style="display: none;">

        </div>
    </div>

    <div class="accordion_filtro-item closed"><img src="https://www.conape.go.cr/wp-content/uploads/2024/06/minus.svg"
            alt="Minus icon">
        <div class="accordion_filtro-header">Áreas de estudio</div>
        <div class="accordion_filtro-content accordion-content-study-areas" style="display: none;">

        </div>
    </div>
</div>
```
JS
```
// Select all elements with class "accordion_filtro-header"
const accordionHeaders = document.querySelectorAll('.accordion_filtro-header');

// Loop through each header element
accordionHeaders.forEach(header => {
  header.addEventListener('click', function() {
    // Get the parent element (the accordion item) of the clicked header
    const item = this.parentElement;

    // Find the image element within the clicked item
    const img = item.querySelector('img');

    // Find the content section element within the clicked item
    const content = item.querySelector('.accordion-content');

    // Toggle "closed" and "open" classes on the item for visual indication
    item.classList.toggle('closed');
    item.classList.toggle('open');

    // Check if the item has the "open" class
    if (item.classList.contains('open')) {
      // Change the image source to "plus.svg" for open state
      img.src = '/wp-content/uploads/2024/06/plus.svg';
    } else {
      // Change the image source to "minus.svg" for closed state
      img.src = '/wp-content/uploads/2024/06/minus.svg';
    }

    // Get all sibling accordion items of the clicked item
    const siblings = item.parentElement.querySelectorAll('.accordion_filtro-item');

    // Loop through each sibling item
    siblings.forEach(sibling => {
      // Check if the current sibling is not the clicked item
      if (sibling !== item) {
        // Hide the content section of sibling items
        sibling.querySelector('.accordion-content').style.display = 'none';
      }
    });

    // Toggle the display of the clicked item's content section
    content.style.display = content.style.display === 'none' ? 'block' : 'none';
  });
});
```
jQuery
```
$(document).ready(function() {
  $('.accordion_filtro-header').click(function() {
    // Get the parent item of the clicked header
    var item = $(this).parent();

    // Toggle the "closed" and "open" classes
    item.toggleClass('closed open');

    // Get the image within the item
    var img = item.find('img');

    // Check the current class to determine image source
    if (item.hasClass('open')) {
      img.attr('src', '/wp-content/uploads/2024/06/plus.svg');
    } else {
      img.attr('src', '/wp-content/uploads/2024/06/minus.svg');
    }

    // Hide all other content sections except the clicked one
    item.siblings('.accordion_filtro-item').find('.accordion-content').hide();
    item.find('.accordion-content').toggle();
  });
});
```
