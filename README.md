# rahulpatildigitalmarketer
Professional Digital Marketing Portfolio
# Clone the repo
git clone https://github.com/rahulpatil2312/rahulpatildigitalmarketer.git
cd rahulpatildigitalmarketer

# Create necessary files
mkdir -p pages styles public

# Create package.json
cat > package.json << 'EOF'
{
  "name": "rahul-portfolio",
  "version": "1.0.0",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "latest",
    "react": "latest",
    "react-dom": "latest",
    "tailwindcss": "latest"
  }
}
EOF

# Create pages/index.tsx with your portfolio homepage
cat > pages/index.tsx << 'EOF'
export default function Home() {
  return (
    <div className="min-h-screen bg-gradient-to-r from-gray-900 to-blue-900 text-white">
      <nav className="bg-black p-4">
        <div className="max-w-6xl mx-auto flex justify-between items-center">
          <h1 className="text-2xl font-bold">Rahul Patil</h1>
          <div className="space-x-6">
            <a href="#about" className="hover:text-blue-400">About</a>
            <a href="#experience" className="hover:text-blue-400">Experience</a>
            <a href="#skills" className="hover:text-blue-400">Skills</a>
            <a href="#contact" className="hover:text-blue-400">Contact</a>
          </div>
        </div>
      </nav>

      <section className="py-20 text-center">
        <h2 className="text-5xl font-bold mb-4">Rahul Patil</h2>
        <p className="text-2xl text-blue-300 mb-8">Digital Marketing Specialist</p>
        <p className="text-xl mb-8">10+ Years of Experience in Performance Marketing, SEO & Paid Ads</p>
        <div className="space-x-4">
          <a href="https://www.linkedin.com/in/rahulpatildigitalmarketer/" target="_blank" className="bg-blue-600 px-6 py-3 rounded hover:bg-blue-700">LinkedIn</a>
          <a href="#contact" className="bg-green-600 px-6 py-3 rounded hover:bg-green-700">Contact Me</a>
        </div>
      </section>

      <section id="about" className="py-16 max-w-6xl mx-auto px-4">
        <h3 className="text-4xl font-bold mb-6">About Me</h3>
        <p className="text-lg mb-4">Results-driven Digital Marketer with 10+ years of experience in Performance Marketing, SEO, Social Media Marketing, and Paid Ads.</p>
        <p className="text-lg">Specialized in content creation, Google My Business optimization, and delivering practical results that drive business growth.</p>
      </section>

      <section id="experience" className="py-16 bg-gray-800 max-w-6xl mx-auto px-4">
        <h3 className="text-4xl font-bold mb-8">Professional Experience</h3>
        <div className="space-y-8">
          <div className="border-l-4 border-blue-500 pl-6">
            <h4 className="text-2xl font-bold">Digital Marketer & Freelancer</h4>
            <p className="text-blue-400">Sept 2025 - Present</p>
            <ul className="mt-4 space-y-2">
              <li>✓ Handled multiple local clients for social media, paid ads, and GMB optimization</li>
              <li>✓ Improved online visibility and engagement</li>
              <li>✓ Managed ad campaigns and content creation</li>
            </ul>
          </div>

          <div className="border-l-4 border-blue-500 pl-6">
            <h4 className="text-2xl font-bold">Atidiv - Senior Online Business Analyst</h4>
            <p className="text-blue-400">Sept 2015 - Aug 2025</p>
            <ul className="mt-4 space-y-2">
              <li>✓ Moderated high volumes of user-generated content</li>
              <li>✓ Ensured content quality and brand safety</li>
              <li>✓ Collaborated with internal teams</li>
            </ul>
          </div>

          <div className="border-l-4 border-blue-500 pl-6">
            <h4 className="text-2xl font-bold">Wipro Limited - Travel & Transport Associate</h4>
            <p className="text-blue-400">March 2015 - Aug 2015</p>
            <ul className="mt-4 space-y-2">
              <li>✓ Managed customer queries and ticketing systems</li>
              <li>✓ Maintained service quality aligned with SLA</li>
            </ul>
          </div>
        </div>
      </section>

      <section id="skills" className="py-16 max-w-6xl mx-auto px-4">
        <h3 className="text-4xl font-bold mb-8">Skills</h3>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
          <div className="bg-gray-800 p-6 rounded-lg">
            <h4 className="text-2xl font-bold text-blue-400 mb-4">Performance Marketing</h4>
            <p>Google Ads (Search, Display, YouTube), Meta Ads, Campaign Setup, A/B Testing, Retargeting</p>
          </div>
          <div className="bg-gray-800 p-6 rounded-lg">
            <h4 className="text-2xl font-bold text-blue-400 mb-4">SEO & Organic</h4>
            <p>Keyword Research, On-Page SEO, Content Optimization, Google Search Console</p>
          </div>
          <div className="bg-gray-800 p-6 rounded-lg">
            <h4 className="text-2xl font-bold text-blue-400 mb-4">Analytics & Tools</h4>
            <p>GA4, Google Ads Manager, Meta Ads Manager, SEMrush, WordPress, Power BI</p>
          </div>
          <div className="bg-gray-800 p-6 rounded-lg">
            <h4 className="text-2xl font-bold text-blue-400 mb-4">Marketing Strategy</h4>
            <p>Lead Generation, Funnel Optimization, Campaign Analysis, Conversion Optimization</p>
          </div>
        </div>
      </section>

      <section className="py-16 bg-gray-800">
        <div className="max-w-6xl mx-auto px-4">
          <h3 className="text-4xl font-bold mb-8">Key Achievements</h3>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div className="bg-blue-600 p-6 rounded-lg text-center">
              <h4 className="text-4xl font-bold mb-2">83%</h4>
              <p className="text-lg">Facebook Views Growth</p>
            </div>
            <div className="bg-green-600 p-6 rounded-lg text-center">
              <h4 className="text-4xl font-bold mb-2">50%+</h4>
              <p className="text-lg">Non-Follower Reach (Facebook)</p>
            </div>
            <div className="bg-purple-600 p-6 rounded-lg text-center">
              <h4 className="text-4xl font-bold mb-2">76%+</h4>
              <p className="text-lg">Non-Follower Reach (Instagram)</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" className="py-16 max-w-6xl mx-auto px-4">
        <h3 className="text-4xl font-bold mb-8 text-center">Get In Touch</h3>
        <div className="text-center space-y-4 mb-8">
          <p className="text-lg">📧 Email: <a href="mailto:rahulpatil305@gmail.com" className="text-blue-400 hover:underline">rahulpatil305@gmail.com</a></p>
          <p className="text-lg">📱 Phone: <a href="tel:+919225343305" className="text-blue-400 hover:underline">+91 9225343305</a></p>
          <p className="text-lg">📍 Location: Pune, India</p>
        </div>
        <div className="text-center space-x-4">
          <a href="https://www.linkedin.com/in/rahulpatildigitalmarketer/" target="_blank" className="bg-blue-600 px-6 py-3 rounded hover:bg-blue-700 inline-block">LinkedIn</a>
          <a href="https://sanket-jadhav-digital-ma-ioyujhd.gamma.site/" target="_blank" className="bg-green-600 px-6 py-3 rounded hover:bg-green-700 inline-block">Portfolio</a>
        </div>
      </section>

      <footer className="bg-black text-center py-8">
        <p>&copy; 2026 Rahul Patil. All rights reserved.</p>
      </footer>
    </div>
  );
}
EOF

# Create pages/_app.tsx
cat > pages/_app.tsx << 'EOF'
import type { AppProps } from 'next/app';

export default function App({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />;
}
EOF

# Create pages/_document.tsx
cat > pages/_document.tsx << 'EOF'
import { Html, Head, Main, NextScript } from 'next/document';

export default function Document() {
  return (
    <Html lang="en">
      <Head>
        <meta charSet="utf-8" />
      </Head>
      <body>
        <Main />
        <NextScript />
      </body>
    </Html>
  );
}
EOF

# Push to GitHub
git add .
git commit -m "Initial portfolio setup with all sections"
git push origin main
