Para alterar a logo basta ir no arquivo platform/viewer/public/config/default.js e editar o trecho:

    whiteLabeling: {
      createLogoComponentFn: function(React) {
          return React.createElement('a', {
            target: '_self',
            rel: 'noopener noreferrer',
            className: 'header-brand',
            href: 'https://gtecnologia.com.br/',
            style: {
              display: 'block',
              textIndent: '-9999px',
              background: 'url(../assets/genesis.png)',
              backgroundSize: 'contain',
              backgroundRepeat: 'no-repeat',
              width: '200px',
              height: '35px',
            },
          });
        }

Em href colocamos o link que irá ser direcionado ao clicar na logo.
Em background colocamos o caminho da imagem.