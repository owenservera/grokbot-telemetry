# sandbox_telemetry_parse — 2026-12-16 03:38:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3249219 lines=7111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3168 |
| `process_role_sample` | 3168 |
| `store_fuse_start` | 765 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 3168} |
| `chromeGpuPssKb` | {'int': 3168} |
| `chromeOtherPssKb` | {'int': 3168} |
| `chromeProcesses` | {'int': 3168} |
| `chromeProfiles` | {'int': 3168} |
| `chromeRendererMaxPssKb` | {'int': 3168} |
| `chromeRendererPssKb` | {'int': 3168} |
| `chromeRenderers` | {'int': 3168} |
| `chromeTabs` | {'int': 3168} |
| `chromeTabsProbedProfiles` | {'int': 3168} |
| `chromeUtilityPssKb` | {'int': 3168} |
| `desktopPssKb` | {'int': 3168} |
| `hostPssKb` | {'int': 3168} |
| `kind` | {'str': 3168} |
| `memAvailableKb` | {'int': 3168} |
| `memTotalKb` | {'int': 3168} |
| `otherPssKb` | {'int': 3168} |
| `processes` | {'int': 3168} |
| `pssFallbackProcesses` | {'int': 3168} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3168} |
| `boundedLogPssKb` | {'int': 3168} |
| `boxNodeOtherPssKb` | {'int': 3168} |
| `cookiePersistPssKb` | {'int': 3168} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3168} |
| `execDaemonWindowProcesses` | {'int': 3168} |
| `execDaemonWindowPssKb` | {'int': 3168} |
| `kind` | {'str': 3168} |
| `playwrightServerPssKb` | {'int': 3168} |
| `playwrightWorkerPssKb` | {'int': 3168} |
| `sandHostPssKb` | {'int': 3168} |
| `sessionSyncPssKb` | {'int': 3168} |
| `supervisorPssKb` | {'int': 3168} |
| `uaGovernorPssKb` | {'int': 3168} |
| `unrecognizedNodeProcesses` | {'int': 3168} |
| `unrecognizedNodePssKb` | {'int': 3168} |
| `webBotAuthPssKb` | {'int': 3168} |
| `windowRouterPssKb` | {'int': 3168} |
| `xfcePanelPssKb` | {'int': 3168} |
| `xvfbPssKb` | {'int': 3168} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 765} |
| `kind` | {'str': 765} |
| `source` | {'str': 765} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3168 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
