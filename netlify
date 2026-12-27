export const config = { path: "/*" };

export default async (request) => {
  const headers = {
    "Content-Type": "application/json; charset=utf-8",
    "Access-Control-Allow-Origin": "*",
    "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
    "Access-Control-Allow-Headers": "Content-Type",
  };

  if (request.method === "OPTIONS") return new Response(null, { status: 204, headers });
  if (request.method === "GET") {
    return new Response(JSON.stringify({ ok: true, status: "Netlify Edge Worker Online" }), { status: 200, headers });
  }
  if (request.method !== "POST") {
    return new Response(JSON.stringify({ ok: false, error: "Method Not Allowed" }), { status: 405, headers });
  }

  try {
    const body = await request.json();
    const q = typeof body.q === "string" ? body.q : "";
    const sl = body.sl || "auto";
    const tl = body.tl || "hi";
    if (!q.trim()) return new Response(JSON.stringify({ ok: true, text: q }), { status: 200, headers });

    const params = new URLSearchParams({ client: "gtx", sl, tl, dt: "t", q });
    const upstream = await fetch("https://translate.googleapis.com/translate_a/single", {
      method: "POST",
      headers: {
        "Content-Type": "application/x-www-form-urlencoded;charset=UTF-8",
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/131.0.0.0 Safari/537.36",
      },
      body: params.toString(),
    });

    if (upstream.status === 429) {
      return new Response(JSON.stringify({ ok: false, error: "429_RateLimit" }), { status: 429, headers });
    }
    if (!upstream.ok) {
      return new Response(JSON.stringify({ ok: false, error: `HTTP_${upstream.status}` }), { status: upstream.status, headers });
    }

    const data = await upstream.json();
    const translated = data[0]
      .filter((p) => Array.isArray(p) && typeof p[0] === "string")
      .map((p) => p[0])
      .join("");

    return new Response(JSON.stringify({ ok: true, text: translated }), { status: 200, headers });
  } catch (err) {
    return new Response(JSON.stringify({ ok: false, error: err?.message || "NetlifyError" }), { status: 500, headers });
  }
};
