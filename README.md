# Site-finan-as.
<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Infinity Finance Max - Recupere seu Crédito</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
      /* Smooth scroll for anchor links */
      html {
        scroll-behavior: smooth;
      }
    </style>
  <script type="importmap">
{
  "imports": {
    "react": "https://aistudiocdn.com/react@^19.2.0",
    "react-dom/": "https://aistudiocdn.com/react-dom@^19.2.0/",
    "react/": "https://aistudiocdn.com/react@^19.2.0/"
  }
}
</script>
</head>
  <body>
    <div id="root"></div>
    <script type="module" src="/index.tsx"></script>
  </body>
</html>
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const rootElement = document.getElementById('root');
if (!rootElement) {
  throw new Error("Could not find root element to mount to");
  
}

const root = ReactDOM.createRoot(rootElement);
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
{
  "name": "Infinity Finance Max",
  "description": "Soluções completas em reabilitação de crédito. A Infinity Finance Max ajuda você a limpar seu nome, aumentar o score, atualizar o rating, regularizar o Bacen e remover processos judiciais.",
  "requestFramePermissions": []
}
import React from 'react';
import Header from './components/Header';
import Hero from './components/Hero';
import Services from './components/Services';
import Testimonials from './components/Testimonials';
import Faq from './components/Faq';
import Hashtags from './components/Hashtags';
import Cta from './components/Cta';
import Footer from './components/Footer';

const App: React.FC = () => {
  return (
    <div className="bg-slate-50 text-slate-800 antialiased">
      <Header />
      <main>
        <Hero />
        <Services />
        <Testimonials />
        <Faq />
        <Hashtags />
        <Cta />
      </main>
      <Footer />
    </div>
  );
};

export default App;
import type React from 'react';

export interface Service {
  icon: React.ReactNode;
  title: string;
  description: string;
}

export interface Testimonial {
  image: string;
  name: string;
  role: string;
  quote: string;
}

export interface FaqItem {
  question: string;
  answer: string;
}
import React from 'react';
import type { Service, Testimonial, FaqItem } from './types';

// Icons
export const ShieldCheckIcon: React.FC<{ className?: string }> = ({ className }) => (
  <svg xmlns="http://www.w3.org/2000/svg" className={className} fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
    <path strokeLinecap="round" strokeLinejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
  </svg>
);

export const TrendingUpIcon: React.FC<{ className?: string }> = ({ className }) => (
  <svg xmlns="http://www.w3.org/2000/svg" className={className} fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
    <path strokeLinecap="round" strokeLinejoin="round" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
  </svg>
);

export const StarIcon: React.FC<{ className?: string }> = ({ className }) => (
  <svg xmlns="http://www.w3.org/2000/svg" className={className} fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
    <path strokeLinecap="round" strokeLinejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.196-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.783-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z" />
  </svg>
);

export const BankIcon: React.FC<{ className?: string }> = ({ className }) => (
  <svg xmlns="http://www.w3.org/2000/svg" className={className} fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
    <path strokeLinecap="round" strokeLinejoin="round" d="M17 9V7a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2m2 4h10a2 2 0 002-2v-6a2 2 0 00-2-2H9a2 2 0 00-2 2v6a2 2 0 002 2zm7-5a2 2 0 11-4 0 2 2 0 014 0z" />
  </svg>
);

export const GavelIcon: React.FC<{ className?: string }> = ({ className }) => (
    <svg xmlns="http://www.w3.org/2000/svg" className={className} fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={2}>
        <path strokeLinecap="round" strokeLinejoin="round" d="M3.75 3.75v4.5m0-4.5h4.5m-4.5 0L9 9M3.75 20.25v-4.5m0 4.5h4.5m-4.5 0L9 15M20.25 3.75h-4.5m4.5 0v4.5m0-4.5L15 9m4.5 11.25h-4.5m4.5 0v-4.5m0 4.5L15 15" />
        <path strokeLinecap="round" strokeLinejoin="round" d="M16.5 21v-5.25a2.25 2.25 0 00-2.25-2.25H9.75A2.25 2.25 0 007.5 15.75V21" />
        <path strokeLinecap="round" strokeLinejoin="round" d="M15 3.75a2.25 2.25 0 00-2.25-2.25H11.25A2.25 2.25 0 009 3.75" />
    </svg>
);


// App Data
export const WHATSAPP_LINK = "https://wa.me/5554992358632?text=Ol%C3%A1!%20Gostaria%20de%20uma%20an%C3%A1lise%20gratuita%20para%20reabilita%C3%A7%C3%A3o%20de%20cr%C3%A9dito.";

export const SERVICES: Service[] = [
  {
    icon: <ShieldCheckIcon className="w-12 h-12 text-emerald-500" />,
    title: "Limpeza de Nome (SPC/Serasa)",
    description: "Removemos restrições e pendências financeiras dos principais órgãos de proteção ao crédito, restaurando sua reputação no mercado.",
  },
  {
    icon: <TrendingUpIcon className="w-12 h-12 text-emerald-500" />,
    title: "Aumento de Score",
    description: "Utilizamos estratégias comprovadas para elevar sua pontuação de crédito, abrindo portas para melhores condições de financiamento e empréstimos.",
  },
  {
    icon: <StarIcon className="w-12 h-12 text-emerald-500" />,
    title: "Atualização de Rating A+",
    description: "Auxiliamos na melhoria do seu Rating Bancário para a classificação máxima (A+), garantindo acesso às melhores taxas e produtos financeiros.",
  },
  {
    icon: <BankIcon className="w-12 h-12 text-emerald-500" />,
    title: "Limpeza de Registrato (Bacen)",
    description: "Regularizamos seu histórico no Sistema de Informações de Crédito (SCR) do Banco Central, eliminando registros de prejuízos e dívidas vencidas.",
  },
   {
    icon: <GavelIcon className="w-12 h-12 text-emerald-500" />,
    title: "Remoção de Processos",
    description: "Atuamos para remover apontamentos de processos judiciais em sites como Escavador e Jusbrasil, protegendo sua imagem e privacidade online.",
  },
];

export const TESTIMONIALS: Testimonial[] = [
  {
    image: 'https://picsum.photos/100/100?random=1',
    name: "Juliana S.",
    role: "Cliente Satisfeita",
    quote: "Eu não acreditava que seria possível limpar meu nome tão rápido. Em menos de 30 dias, meu score subiu e consegui financiar meu carro. Recomendo demais!",
  },
  {
    image: 'https://picsum.photos/100/100?random=2',
    name: "Marcos A.",
    role: "Empreendedor",
    quote: "Os processos que apareciam no Jusbrasil estavam atrapalhando meus negócios. A equipe resolveu tudo com discrição e agilidade. Serviço impecável.",
  },
  {
    image: 'https://picsum.photos/100/100?random=3',
    name: "Carla P.",
    role: "Servidora Pública",
    quote: "Meu sonho era comprar minha casa própria, mas o rating baixo impedia. Com a consultoria, alcancei o Rating A+ e realizei meu sonho. Gratidão eterna!",
  },
];

export const FAQ_ITEMS: FaqItem[] = [
  {
    question: "O serviço de vocês é legal?",
    answer: "Sim, todos os nossos procedimentos são 100% legais e baseados em brechas e direitos previstos no Código de Defesa do Consumidor e outras legislações vigentes. Atuamos de forma ética e transparente."
  },
  {
    question: "Quanto tempo leva para ver os resultados?",
    answer: "O prazo pode variar dependendo do caso, mas muitos de nossos clientes começam a ver resultados significativos, como o aumento de score e a remoção de dívidas, em um período de 30 a 60 dias."
  },
  {
    question: "Quais são as garantias do serviço?",
    answer: "Oferecemos garantia em contrato. Caso os resultados acordados não sejam alcançados no prazo estipulado, você terá o suporte necessário até a resolução completa do seu caso. A sua satisfação é nossa prioridade."
  },
  {
    question: "Preciso pagar as dívidas para limpar o nome?",
    answer: "Nossos métodos permitem a remoção dos apontamentos dos órgãos de crédito antes mesmo da quitação total da dívida, através de negociações estratégicas e ações amparadas por lei. Isso te dá poder de barganha para negociar o débito posteriormente."
  }
];

export const HASHTAGS: string[] = [
  '#limpanome', '#scorealto', '#creditoaprovado', '#liberdadefinanceira', '#reabilitacaodecredito',
  '#aumentoscore', '#ratingbancario', '#bacen', '#serasa', '#spc', '#adeusdividas', '#consultoriafinanceira',
  '#planejamentofinanceiro', '#cartaodecredito', '#financiamento', '#emprestimo', '#remocaodeprocessos', '#jusbrasil', '#escavador'
];
import React, { useState } from 'react';
import { ShieldCheckIcon, WHATSAPP_LINK } from '../constants';

const Header: React.FC = () => {
  const [isMenuOpen, setIsMenuOpen] = useState(false);

  const navLinks = [
    { href: '#services', text: 'Serviços' },
    { href: '#testimonials', text: 'Depoimentos' },
    { href: '#faq', text: 'Dúvidas' },
  ];

  return (
    <header className="bg-white/80 backdrop-blur-lg sticky top-0 z-50 shadow-md">
      <div className="container mx-auto px-6 py-3 flex justify-between items-center">
        <a href="#" className="flex items-center gap-2">
          <ShieldCheckIcon className="w-8 h-8 text-emerald-600" />
          <span className="text-xl font-bold text-slate-800">Infinity Finance Max</span>
        </a>
        
        <nav className="hidden md:flex items-center gap-8">
          {navLinks.map((link) => (
            <a key={link.href} href={link.href} className="text-slate-600 hover:text-emerald-600 transition-colors font-medium">
              {link.text}
            </a>
          ))}
        </nav>

        <a
          href={WHATSAPP_LINK}
          target="_blank"
          rel="noopener noreferrer"
          className="hidden md:inline-block bg-emerald-500 text-white font-bold py-2 px-6 rounded-lg hover:bg-emerald-600 transition-all shadow-lg hover:shadow-xl transform hover:-translate-y-0.5"
        >
          Fale Conosco
        </a>
        
        <button
          onClick={() => setIsMenuOpen(!isMenuOpen)}
          className="md:hidden text-slate-700 focus:outline-none"
          aria-label="Toggle menu"
        >
          <svg xmlns="http://www.w3.org/2000/svg" className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d={isMenuOpen ? "M6 18L18 6M6 6l12 12" : "M4 6h16M4 12h16m-7 6h7"} />
          </svg>
        </button>
      </div>
      
      {isMenuOpen && (
        <div className="md:hidden bg-white shadow-lg">
          <nav className="flex flex-col items-center gap-4 py-4">
            {navLinks.map((link) => (
              <a key={link.href} href={link.href} onClick={() => setIsMenuOpen(false)} className="text-slate-600 hover:text-emerald-600 transition-colors font-medium text-lg">
                {link.text}
              </a>
            ))}
            <a
              href={WHATSAPP_LINK}
              target="_blank"
              rel="noopener noreferrer"
              className="mt-2 bg-emerald-500 text-white font-bold py-3 px-8 rounded-lg hover:bg-emerald-600 transition-all shadow-lg w-full text-center"
            >
              Fale Conosco
            </a>
          </nav>
        </div>
      )}
    </header>
  );
};

export default Header;
import React from 'react';
import { WHATSAPP_LINK } from '../constants';

const Hero: React.FC = () => {
  return (
    <section className="relative bg-white pt-20 pb-24 md:pt-32 md:pb-32">
      <div className="absolute inset-0 bg-cover bg-center opacity-10" style={{backgroundImage: `url('https://picsum.photos/1920/1080?grayscale&blur=2')`}}></div>
      <div className="container mx-auto px-6 text-center relative z-10">
        <h1 className="text-4xl md:text-6xl font-extrabold text-slate-900 leading-tight mb-4">
          Recupere seu Crédito e Conquiste sua <span className="text-emerald-600">Liberdade Financeira</span>.
        </h1>
        <p className="text-lg md:text-xl text-slate-600 max-w-3xl mx-auto mb-8">
          Soluções completas para limpar seu nome, aumentar seu score e remover processos judiciais. Volte a ter crédito no mercado e realize seus sonhos!
        </p>
        <a
          href={WHATSAPP_LINK}
          target="_blank"
          rel="noopener noreferrer"
          className="inline-block bg-emerald-500 text-white font-bold text-lg py-4 px-10 rounded-lg hover:bg-emerald-600 transition-all shadow-2xl hover:shadow-emerald-400/50 transform hover:-translate-y-1"
        >
          QUERO UMA ANÁLISE GRATUITA
        </a>
        <p className="mt-4 text-sm text-slate-500">Consulta 100% segura e sigilosa.</p>
      </div>
    </section>
  );
};

export default Hero;
import React from 'react';
import { SERVICES } from '../constants';
import type { Service } from '../types';

const ServiceCard: React.FC<{ service: Service }> = ({ service }) => (
  <div className="bg-white p-8 rounded-xl shadow-lg hover:shadow-2xl hover:-translate-y-2 transition-all duration-300 flex flex-col items-center text-center">
    <div className="mb-4">
      {service.icon}
    </div>
    <h3 className="text-xl font-bold text-slate-800 mb-2">{service.title}</h3>
    <p className="text-slate-600 leading-relaxed">{service.description}</p>
  </div>
);

const Services: React.FC = () => {
  return (
    <section id="services" className="py-20 bg-slate-100">
      <div className="container mx-auto px-6">
        <div className="text-center mb-12">
          <h2 className="text-3xl md:text-4xl font-extrabold text-slate-900">Nossas Soluções para Você</h2>
          <p className="text-lg text-slate-600 mt-2 max-w-2xl mx-auto">Oferecemos um portfólio completo para restaurar sua saúde financeira.</p>
        </div>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          {SERVICES.map((service, index) => (
            <ServiceCard key={index} service={service} />
          ))}
        </div>
      </div>
    </section>
  );
};

export default Services;
import React from 'react';
import { TESTIMONIALS } from '../constants';
import type { Testimonial } from '../types';
import { StarIcon } from '../constants';

const TestimonialCard: React.FC<{ testimonial: Testimonial }> = ({ testimonial }) => (
  <div className="bg-white p-8 rounded-xl shadow-lg flex flex-col h-full">
    <div className="flex items-center mb-4">
      <img src={testimonial.image} alt={testimonial.name} className="w-16 h-16 rounded-full mr-4 object-cover" />
      <div>
        <h4 className="font-bold text-slate-800">{testimonial.name}</h4>
        <p className="text-sm text-slate-500">{testimonial.role}</p>
      </div>
    </div>
    <div className="flex text-yellow-400 mb-4">
      {[...Array(5)].map((_, i) => <StarIcon key={i} className="w-5 h-5 fill-current" />)}
    </div>
    <p className="text-slate-600 italic flex-grow">"{testimonial.quote}"</p>
  </div>
);

const Testimonials: React.FC = () => {
  return (
    <section id="testimonials" className="py-20 bg-white">
      <div className="container mx-auto px-6">
        <div className="text-center mb-12">
          <h2 className="text-3xl md:text-4xl font-extrabold text-slate-900">Quem Fez, Recomenda</h2>
          <p className="text-lg text-slate-600 mt-2 max-w-2xl mx-auto">Veja o que nossos clientes dizem sobre a transformação que proporcionamos.</p>
        </div>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          {TESTIMONIALS.map((testimonial, index) => (
            <TestimonialCard key={index} testimonial={testimonial} />
          ))}
        </div>
      </div>
    </section>
  );
};

export default Testimonials;
import React, { useState } from 'react';
import { FAQ_ITEMS } from '../constants';

const FaqItemComponent: React.FC<{ item: { question: string, answer: string }, isOpen: boolean, onClick: () => void }> = ({ item, isOpen, onClick }) => {
  return (
    <div className="border-b border-slate-200">
      <button
        className="w-full flex justify-between items-center text-left py-5 px-4 focus:outline-none"
        onClick={onClick}
      >
        <span className="text-lg font-semibold text-slate-800">{item.question}</span>
        <span className={`transform transition-transform duration-300 ${isOpen ? 'rotate-180' : ''}`}>
          <svg xmlns="http://www.w3.org/2000/svg" className="h-6 w-6 text-emerald-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M19 9l-7 7-7-7" />
          </svg>
        </span>
      </button>
      <div className={`overflow-hidden transition-all duration-300 ease-in-out ${isOpen ? 'max-h-96' : 'max-h-0'}`}>
        <div className="px-4 pb-5 text-slate-600">
          <p>{item.answer}</p>
        </div>
      </div>
    </div>
  );
};

const Faq: React.FC = () => {
  const [openIndex, setOpenIndex] = useState<number | null>(0);

  const handleClick = (index: number) => {
    setOpenIndex(openIndex === index ? null : index);
  };

  return (
    <section id="faq" className="py-20 bg-slate-100">
      <div className="container mx-auto px-6">
        <div className="text-center mb-12">
          <h2 className="text-3xl md:text-4xl font-extrabold text-slate-900">Perguntas Frequentes</h2>
          <p className="text-lg text-slate-600 mt-2 max-w-2xl mx-auto">Tire suas principais dúvidas sobre nossos serviços e metodologia.</p>
        </div>
        <div className="max-w-3xl mx-auto bg-white rounded-lg shadow-lg">
          {FAQ_ITEMS.map((item, index) => (
            <FaqItemComponent
              key={index}
              item={item}
              isOpen={openIndex === index}
              onClick={() => handleClick(index)}
            />
          ))}
        </div>
      </div>
    </section>
  );
};

export default Faq;
import React, { useState } from 'react';
import { HASHTAGS } from '../constants';

const Hashtags: React.FC = () => {
  const [copied, setCopied] = useState(false);

  const copyToClipboard = () => {
    navigator.clipboard.writeText(HASHTAGS.join(' '));
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
  };

  return (
    <section id="hashtags" className="py-20 bg-white">
      <div className="container mx-auto px-6 text-center">
        <h2 className="text-3xl md:text-4xl font-extrabold text-slate-900">Impulsione seu Alcance</h2>
        <p className="text-lg text-slate-600 mt-2 max-w-2xl mx-auto mb-8">Use estas hashtags em suas redes sociais para se conectar com o público certo.</p>
        <div className="max-w-4xl mx-auto flex flex-wrap justify-center gap-3">
          {HASHTAGS.map((tag, index) => (
            <span key={index} className="bg-emerald-100 text-emerald-800 text-sm font-medium px-4 py-2 rounded-full">
              {tag}
            </span>
          ))}
        </div>
        <button
          onClick={copyToClipboard}
          className="mt-10 bg-slate-800 text-white font-bold py-3 px-8 rounded-lg hover:bg-slate-900 transition-all shadow-lg"
        >
          {copied ? 'Copiado com Sucesso!' : 'Copiar Hashtags'}
        </button>
      </div>
    </section>
  );
};

export default Hashtags;
import React, { useState, type ChangeEvent, type FormEvent } from 'react';
import { WHATSAPP_LINK } from '../constants';

const Cta: React.FC = () => {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: '',
  });
  const [submitted, setSubmitted] = useState(false);

  const handleChange = (e: ChangeEvent<HTMLInputElement | HTMLTextAreaElement>) => {
    const { name, value } = e.target;
    setFormData(prevData => ({
      ...prevData,
      [name]: value,
    }));
  };

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const { name, email, message } = formData;
    if (!name.trim() || !email.trim() || !message.trim()) {
      alert('Por favor, preencha todos os campos.');
      return;
    }

    const companyName = "Infinity Finance Max";
    const phone = "5554992358632";
    const text = `Olá, ${companyName}! Meu nome é ${name}. Gostaria de mais informações sobre seus serviços.\n\nEmail: ${email}\nMensagem: ${message}`;
    const encodedText = encodeURIComponent(text);
    const whatsappUrl = `https://wa.me/${phone}?text=${encodedText}`;

    window.open(whatsappUrl, '_blank');
    
    setSubmitted(true);
    setFormData({ name: '', email: '', message: '' });

    setTimeout(() => {
        setSubmitted(false);
    }, 5000);
  };

  return (
    <section className="bg-emerald-600">
      <div className="container mx-auto px-6 py-16">
        <div className="text-center">
          <h2 className="text-3xl md:text-4xl font-extrabold text-white mb-4">
            Pronto para Mudar sua Vida Financeira?
          </h2>
          <p className="text-emerald-100 text-lg max-w-2xl mx-auto mb-8">
            Não espere mais para ter o crédito que você merece. Fale com um de nossos especialistas agora mesmo e dê o primeiro passo.
          </p>
          <a
            href={WHATSAPP_LINK}
            target="_blank"
            rel="noopener noreferrer"
            className="inline-block bg-white text-emerald-600 font-bold text-lg py-4 px-10 rounded-lg hover:bg-emerald-50 transition-all shadow-2xl transform hover:-translate-y-1"
          >
            FALAR COM ESPECIALISTA
          </a>
        </div>

        <div className="mt-16 max-w-2xl mx-auto bg-white/10 backdrop-blur-sm p-8 rounded-xl shadow-2xl">
          <h3 className="text-2xl font-bold text-white mb-6 text-center">Ou deixe sua mensagem</h3>
          {submitted ? (
            <div className="text-center bg-emerald-500 text-white font-bold py-4 px-6 rounded-lg">
              <p>Obrigado pelo seu contato!</p>
              <p className="font-normal text-sm mt-1">Sua mensagem foi redirecionada para o WhatsApp.</p>
            </div>
          ) : (
            <form onSubmit={handleSubmit} className="space-y-6">
              <div>
                <label htmlFor="name" className="block text-sm font-medium text-emerald-100 mb-1">Nome Completo</label>
                <input
                  type="text"
                  name="name"
                  id="name"
                  value={formData.name}
                  onChange={handleChange}
                  required
                  className="w-full bg-white/20 border border-white/30 text-white rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-white placeholder-emerald-200"
                  placeholder="Seu nome"
                />
              </div>
              <div>
                <label htmlFor="email" className="block text-sm font-medium text-emerald-100 mb-1">Email</label>
                <input
                  type="email"
                  name="email"
                  id="email"
                  value={formData.email}
                  onChange={handleChange}
                  required
                  className="w-full bg-white/20 border border-white/30 text-white rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-white placeholder-emerald-200"
                  placeholder="seu@email.com"
                />
              </div>
              <div>
                <label htmlFor="message" className="block text-sm font-medium text-emerald-100 mb-1">Mensagem</label>
                <textarea
                  name="message"
                  id="message"
                  rows={4}
                  value={formData.message}
                  onChange={handleChange}
                  required
                  className="w-full bg-white/20 border border-white/30 text-white rounded-lg px-4 py-3 focus:outline-none focus:ring-2 focus:ring-white placeholder-emerald-200"
                  placeholder="Como podemos te ajudar?"
                />
              </div>
              <div>
                <button
                  type="submit"
                  className="w-full bg-white text-emerald-600 font-bold text-lg py-3 px-10 rounded-lg hover:bg-emerald-50 transition-all shadow-2xl transform hover:-translate-y-0.5"
                >
                  Enviar para WhatsApp
                </button>
              </div>
            </form>
          )}
        </div>
      </div>
    </section>
  );
};

export default Cta;
import React from 'react';
import { WHATSAPP_LINK } from '../constants';

// SVG icon components for social media
const InstagramIcon: React.FC = () => (
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" className="w-6 h-6">
        <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.85s-.011 3.584-.069 4.85c-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07s-3.584-.012-4.85-.07c-3.252-.148-4.771-1.691-4.919-4.919-.058-1.265-.069-1.645-.069-4.85s.011-3.584.069-4.85c.149-3.225 1.664-4.771 4.919-4.919 1.266-.058 1.644-.07 4.85-.07zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948s.014 3.667.072 4.947c.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072s3.667-.014 4.947-.072c4.358-.2 6.78-2.618 6.98-6.98.058-1.281.072-1.689.072-4.947s-.014-3.667-.072-4.947c-.2-4.358-2.618-6.78-6.98-6.98-1.281-.059-1.689-.073-4.948-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.162 6.162 6.162 6.162-2.759 6.162-6.162-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4s1.791-4 4-4 4 1.79 4 4-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44 1.441-.645 1.441-1.44-.645-1.44-1.441-1.44z"/>
    </svg>
);

const WhatsAppIcon: React.FC = () => (
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" className="w-6 h-6">
        <path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.894 11.892-1.99-.001-3.951-.5-5.688-1.448l-6.305 1.654zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.434 9.889-9.885.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.149-.669.149-.198.297-.768.967-.941 1.165-.173.198-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01s-.521.074-.792.372c-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.626.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414z"/>
    </svg>
);


const Footer: React.FC = () => {
  return (
    <footer className="bg-slate-800 text-slate-300">
      <div className="container mx-auto px-6 py-8 text-center">
        <div className="flex justify-center gap-6 mb-6">
            <a href="https://www.instagram.com" target="_blank" rel="noopener noreferrer" aria-label="Instagram" className="text-slate-400 hover:text-white transition-colors duration-300">
                <InstagramIcon />
            </a>
            <a href={WHATSAPP_LINK} target="_blank" rel="noopener noreferrer" aria-label="WhatsApp" className="text-slate-400 hover:text-white transition-colors duration-300">
                <WhatsAppIcon />
            </a>
        </div>
        <p>&copy; {new Date().getFullYear()} Infinity Finance Max. Todos os direitos reservados.</p>
        <p className="text-sm text-slate-400 mt-2">As informações contidas nesta página são para fins informativos. Consulte um especialista para uma análise do seu caso.</p>
      </div>
    </footer>
  );
};

export default Footer;
