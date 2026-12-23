# sandbox_telemetry_parse — 2026-12-23 04:20:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8196625 lines=17784
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7995 |
| `process_role_sample` | 7995 |
| `store_fuse_start` | 1782 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7995} |
| `chromeGpuPssKb` | {'int': 7995} |
| `chromeOtherPssKb` | {'int': 7995} |
| `chromeProcesses` | {'int': 7995} |
| `chromeProfiles` | {'int': 7995} |
| `chromeRendererMaxPssKb` | {'int': 7995} |
| `chromeRendererPssKb` | {'int': 7995} |
| `chromeRenderers` | {'int': 7995} |
| `chromeTabs` | {'int': 7995} |
| `chromeTabsProbedProfiles` | {'int': 7995} |
| `chromeUtilityPssKb` | {'int': 7995} |
| `desktopPssKb` | {'int': 7995} |
| `hostPssKb` | {'int': 7995} |
| `kind` | {'str': 7995} |
| `memAvailableKb` | {'int': 7995} |
| `memTotalKb` | {'int': 7995} |
| `otherPssKb` | {'int': 7995} |
| `processes` | {'int': 7995} |
| `pssFallbackProcesses` | {'int': 7995} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7995} |
| `boundedLogPssKb` | {'int': 7995} |
| `boxNodeOtherPssKb` | {'int': 7995} |
| `cookiePersistPssKb` | {'int': 7995} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7995} |
| `execDaemonWindowProcesses` | {'int': 7995} |
| `execDaemonWindowPssKb` | {'int': 7995} |
| `kind` | {'str': 7995} |
| `playwrightServerPssKb` | {'int': 7995} |
| `playwrightWorkerPssKb` | {'int': 7995} |
| `sandHostPssKb` | {'int': 7995} |
| `sessionSyncPssKb` | {'int': 7995} |
| `supervisorPssKb` | {'int': 7995} |
| `uaGovernorPssKb` | {'int': 7995} |
| `unrecognizedNodeProcesses` | {'int': 7995} |
| `unrecognizedNodePssKb` | {'int': 7995} |
| `webBotAuthPssKb` | {'int': 7995} |
| `windowRouterPssKb` | {'int': 7995} |
| `xfcePanelPssKb` | {'int': 7995} |
| `xvfbPssKb` | {'int': 7995} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1782} |
| `kind` | {'str': 1782} |
| `source` | {'str': 1782} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7995 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
