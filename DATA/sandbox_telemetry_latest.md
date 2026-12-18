# sandbox_telemetry_parse — 2026-12-18 18:42:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6046592 lines=13123
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5897 |
| `process_role_sample` | 5897 |
| `store_fuse_start` | 1319 |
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
| `chromeBrowserPssKb` | {'int': 5897} |
| `chromeGpuPssKb` | {'int': 5897} |
| `chromeOtherPssKb` | {'int': 5897} |
| `chromeProcesses` | {'int': 5897} |
| `chromeProfiles` | {'int': 5897} |
| `chromeRendererMaxPssKb` | {'int': 5897} |
| `chromeRendererPssKb` | {'int': 5897} |
| `chromeRenderers` | {'int': 5897} |
| `chromeTabs` | {'int': 5897} |
| `chromeTabsProbedProfiles` | {'int': 5897} |
| `chromeUtilityPssKb` | {'int': 5897} |
| `desktopPssKb` | {'int': 5897} |
| `hostPssKb` | {'int': 5897} |
| `kind` | {'str': 5897} |
| `memAvailableKb` | {'int': 5897} |
| `memTotalKb` | {'int': 5897} |
| `otherPssKb` | {'int': 5897} |
| `processes` | {'int': 5897} |
| `pssFallbackProcesses` | {'int': 5897} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5897} |
| `boundedLogPssKb` | {'int': 5897} |
| `boxNodeOtherPssKb` | {'int': 5897} |
| `cookiePersistPssKb` | {'int': 5897} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5897} |
| `execDaemonWindowProcesses` | {'int': 5897} |
| `execDaemonWindowPssKb` | {'int': 5897} |
| `kind` | {'str': 5897} |
| `playwrightServerPssKb` | {'int': 5897} |
| `playwrightWorkerPssKb` | {'int': 5897} |
| `sandHostPssKb` | {'int': 5897} |
| `sessionSyncPssKb` | {'int': 5897} |
| `supervisorPssKb` | {'int': 5897} |
| `uaGovernorPssKb` | {'int': 5897} |
| `unrecognizedNodeProcesses` | {'int': 5897} |
| `unrecognizedNodePssKb` | {'int': 5897} |
| `webBotAuthPssKb` | {'int': 5897} |
| `windowRouterPssKb` | {'int': 5897} |
| `xfcePanelPssKb` | {'int': 5897} |
| `xvfbPssKb` | {'int': 5897} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1319} |
| `kind` | {'str': 1319} |
| `source` | {'str': 1319} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5897 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
