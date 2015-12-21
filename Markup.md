`**default markup for sections**`

`<pre>`

`<div class="section">`
  `<div class="container">`

      `<div class="section-heading">`

         `<h2 class="section-title">title</h2>`

         `<p>....`

      `</div>`
      `<div class="section-body copy">`

        `<h2>...`
        `<p>....`
      `</div>`

  `</div>`

`</div>`

`**style**`

`.section {`
   `....`
`}`

`.section-header {`
   `....`
`}`

`.section-title {`
   `....`
`}`

`.section-body {`
   `....`

   `&.copy {`
     `h2 {}`
     `p {}`
   `}`
`}`


`**New Section Override**`
`<div class="section section-clients">`
  `<div class="container">`
      `<div class="section-heading">`
         `<h2 class="section-title">title</h2>`
      `</div>`
      `<div class="section-body">`
        `<ul class="brands">`
             `<li>...`
                `<img>...`
        `</ul>`
      `</div>`
  `</div>`
`</div>`


`.section-clients {`
  `.section-title {`
    `....`
  `}`

  `.section-body {`
    `.../`
  `}`

  `.brand {  // pwd ra i.nested basta specific style`
    `margin-top: 30px;`

    `> li {`
     `}`
  `}`

`}`

`.brands {  // note ayaw i.nested ni sa .section-clients and default css kay para ma resused ra pud nato sa    `
  `......`

  `> li {`
    `> img {`
    `}`
  `}`
`}`
`</pre>`