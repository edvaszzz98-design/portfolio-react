npx create-vite@latest portfolio-react
http://localhost:5173
function Sobre() {
  return (
    <section>
      <h2>Sobre Mim</h2>
      <p>
        Meu nome é Edvan, tenho 23 anos e estou fazendo o curso de Desenvolvimento de Sistemas.
      </p>
    </section>
  );
}

export default Sobre;function Projetos() {
  const projetos = [
    {
      titulo: "Portfólio Pessoal",
      descricao: "Meu site feito com HTML, CSS e JavaScript",
      link: "https://github.com/edvaszzz98-design"
    },
    {
      titulo: "Projeto de Estudos",
      descricao: "Sistema simples feito durante o curso",
      link: "https://github.com/edvaszzz98-design"
    }
  ];

  return (
    <section>
      <h2>Meus Projetos</h2>

      {projetos.map((p, index) => (
        <div key={index}>
          <h3>{p.titulo}</h3>
          <p>{p.descricao}</p>
          <a href={p.link} target="_blank">Ver no GitHub</a>
        </div>
      ))}
    </section>
  );
}

export default Projetos;import Sobre from "./components/Sobre";
import Projetos from "./components/Projetos";

function App() {
  return (
    <div>
      <h1>Edvan</h1>

      <Sobre />
      <Projetos />

      <footer>
        © 2026 - Edvan
      </footer>
    </div>
  );
}
