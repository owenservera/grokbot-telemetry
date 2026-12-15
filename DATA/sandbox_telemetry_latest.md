# sandbox_telemetry_parse — 2026-12-15 09:32:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2456704 lines=5394
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2397 |
| `process_role_sample` | 2397 |
| `store_fuse_start` | 592 |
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
| `chromeBrowserPssKb` | {'int': 2397} |
| `chromeGpuPssKb` | {'int': 2397} |
| `chromeOtherPssKb` | {'int': 2397} |
| `chromeProcesses` | {'int': 2397} |
| `chromeProfiles` | {'int': 2397} |
| `chromeRendererMaxPssKb` | {'int': 2397} |
| `chromeRendererPssKb` | {'int': 2397} |
| `chromeRenderers` | {'int': 2397} |
| `chromeTabs` | {'int': 2397} |
| `chromeTabsProbedProfiles` | {'int': 2397} |
| `chromeUtilityPssKb` | {'int': 2397} |
| `desktopPssKb` | {'int': 2397} |
| `hostPssKb` | {'int': 2397} |
| `kind` | {'str': 2397} |
| `memAvailableKb` | {'int': 2397} |
| `memTotalKb` | {'int': 2397} |
| `otherPssKb` | {'int': 2397} |
| `processes` | {'int': 2397} |
| `pssFallbackProcesses` | {'int': 2397} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2397} |
| `boundedLogPssKb` | {'int': 2397} |
| `boxNodeOtherPssKb` | {'int': 2397} |
| `cookiePersistPssKb` | {'int': 2397} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2397} |
| `execDaemonWindowProcesses` | {'int': 2397} |
| `execDaemonWindowPssKb` | {'int': 2397} |
| `kind` | {'str': 2397} |
| `playwrightServerPssKb` | {'int': 2397} |
| `playwrightWorkerPssKb` | {'int': 2397} |
| `sandHostPssKb` | {'int': 2397} |
| `sessionSyncPssKb` | {'int': 2397} |
| `supervisorPssKb` | {'int': 2397} |
| `uaGovernorPssKb` | {'int': 2397} |
| `unrecognizedNodeProcesses` | {'int': 2397} |
| `unrecognizedNodePssKb` | {'int': 2397} |
| `webBotAuthPssKb` | {'int': 2397} |
| `windowRouterPssKb` | {'int': 2397} |
| `xfcePanelPssKb` | {'int': 2397} |
| `xvfbPssKb` | {'int': 2397} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 592} |
| `kind` | {'str': 592} |
| `source` | {'str': 592} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2397 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
