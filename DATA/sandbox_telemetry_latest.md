# sandbox_telemetry_parse — 2026-12-15 06:13:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2317771 lines=5090
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2262 |
| `process_role_sample` | 2262 |
| `store_fuse_start` | 558 |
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
| `chromeBrowserPssKb` | {'int': 2262} |
| `chromeGpuPssKb` | {'int': 2262} |
| `chromeOtherPssKb` | {'int': 2262} |
| `chromeProcesses` | {'int': 2262} |
| `chromeProfiles` | {'int': 2262} |
| `chromeRendererMaxPssKb` | {'int': 2262} |
| `chromeRendererPssKb` | {'int': 2262} |
| `chromeRenderers` | {'int': 2262} |
| `chromeTabs` | {'int': 2262} |
| `chromeTabsProbedProfiles` | {'int': 2262} |
| `chromeUtilityPssKb` | {'int': 2262} |
| `desktopPssKb` | {'int': 2262} |
| `hostPssKb` | {'int': 2262} |
| `kind` | {'str': 2262} |
| `memAvailableKb` | {'int': 2262} |
| `memTotalKb` | {'int': 2262} |
| `otherPssKb` | {'int': 2262} |
| `processes` | {'int': 2262} |
| `pssFallbackProcesses` | {'int': 2262} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2262} |
| `boundedLogPssKb` | {'int': 2262} |
| `boxNodeOtherPssKb` | {'int': 2262} |
| `cookiePersistPssKb` | {'int': 2262} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2262} |
| `execDaemonWindowProcesses` | {'int': 2262} |
| `execDaemonWindowPssKb` | {'int': 2262} |
| `kind` | {'str': 2262} |
| `playwrightServerPssKb` | {'int': 2262} |
| `playwrightWorkerPssKb` | {'int': 2262} |
| `sandHostPssKb` | {'int': 2262} |
| `sessionSyncPssKb` | {'int': 2262} |
| `supervisorPssKb` | {'int': 2262} |
| `uaGovernorPssKb` | {'int': 2262} |
| `unrecognizedNodeProcesses` | {'int': 2262} |
| `unrecognizedNodePssKb` | {'int': 2262} |
| `webBotAuthPssKb` | {'int': 2262} |
| `windowRouterPssKb` | {'int': 2262} |
| `xfcePanelPssKb` | {'int': 2262} |
| `xvfbPssKb` | {'int': 2262} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 558} |
| `kind` | {'str': 558} |
| `source` | {'str': 558} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2262 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
