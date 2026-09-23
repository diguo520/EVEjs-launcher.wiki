# Appendix B: a runnable loader skeleton

```js
/**
 * Runs more than once: always install only once.
 * require paths resolve from the SERVER ROOT; never require huge server modules.
 */
if (!globalThis.__myFirstMod) {
  globalThis.__myFirstMod = true;

  const sessionRegistry = require('./src/services/chat/sessionRegistry');
  const chatHub = require('./src/services/chat/chatHub');

  // 🟨 There is a grace period after login: the session may not be ready yet, so wait a bit
  const timer = setInterval(() => {
    try {
      const online = sessionRegistry.list ? sessionRegistry.list() : [];
      for (const s of online) {
        if (s && s.characterId && !globalThis.__greeted?.[s.characterId]) {
          globalThis.__greeted = globalThis.__greeted || {};
          globalThis.__greeted[s.characterId] = true;
          chatHub.sendSystemMessage(s, 'Welcome back, pilot');
        }
      }
    } catch (e) {
      // failing silently beats taking the whole server down
    }
  }, 5000);
  timer.unref?.();
}
```

🟨 The server APIs used above are **verified working**: `src/services/chat/sessionRegistry` (online sessions) and `src/services/chat/chatHub` (system messages). Interfaces can change between EveJS versions — check what your version exports.
