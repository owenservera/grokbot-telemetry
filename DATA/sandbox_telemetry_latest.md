# sandbox_telemetry_parse — 2026-12-15 10:33:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2500032 lines=5490
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2439 |
| `process_role_sample` | 2439 |
| `store_fuse_start` | 604 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2439} |
| `chromeGpuPssKb` | {'int': 2439} |
| `chromeOtherPssKb` | {'int': 2439} |
| `chromeProcesses` | {'int': 2439} |
| `chromeProfiles` | {'int': 2439} |
| `chromeRendererMaxPssKb` | {'int': 2439} |
| `chromeRendererPssKb` | {'int': 2439} |
| `chromeRenderers` | {'int': 2439} |
| `chromeTabs` | {'int': 2439} |
| `chromeTabsProbedProfiles` | {'int': 2439} |
| `chromeUtilityPssKb` | {'int': 2439} |
| `desktopPssKb` | {'int': 2439} |
| `hostPssKb` | {'int': 2439} |
| `kind` | {'str': 2439} |
| `memAvailableKb` | {'int': 2439} |
| `memTotalKb` | {'int': 2439} |
| `otherPssKb` | {'int': 2439} |
| `processes` | {'int': 2439} |
| `pssFallbackProcesses` | {'int': 2439} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2439} |
| `boundedLogPssKb` | {'int': 2439} |
| `boxNodeOtherPssKb` | {'int': 2439} |
| `cookiePersistPssKb` | {'int': 2439} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2439} |
| `execDaemonWindowProcesses` | {'int': 2439} |
| `execDaemonWindowPssKb` | {'int': 2439} |
| `kind` | {'str': 2439} |
| `playwrightServerPssKb` | {'int': 2439} |
| `playwrightWorkerPssKb` | {'int': 2439} |
| `sandHostPssKb` | {'int': 2439} |
| `sessionSyncPssKb` | {'int': 2439} |
| `supervisorPssKb` | {'int': 2439} |
| `uaGovernorPssKb` | {'int': 2439} |
| `unrecognizedNodeProcesses` | {'int': 2439} |
| `unrecognizedNodePssKb` | {'int': 2439} |
| `webBotAuthPssKb` | {'int': 2439} |
| `windowRouterPssKb` | {'int': 2439} |
| `xfcePanelPssKb` | {'int': 2439} |
| `xvfbPssKb` | {'int': 2439} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 604} |
| `kind` | {'str': 604} |
| `source` | {'str': 604} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2439 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
