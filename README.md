# cooking-site
Кулинарный сайт который будет вам помогать с готовкой расчитывать кбжу и озвучивать каждое ваше действие
{
  "name": "cooking-site",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "14.2.5",
    "react": "18.3.1",
    "react-dom": "18.3.1"
  }
}
/** @type {import('next').NextConfig} */
const nextConfig = {};
module.exports = nextConfig;
export const metadata = { title: "Кулинария" };

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ru">
      <body style={{ margin: 0 }}>{children}</body>
    </html>
  );
}
