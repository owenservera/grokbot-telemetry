# sandbox_telemetry_parse — 2026-12-22 22:41:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7962254 lines=17277
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7767 |
| `process_role_sample` | 7767 |
| `store_fuse_start` | 1731 |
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
| `chromeBrowserPssKb` | {'int': 7767} |
| `chromeGpuPssKb` | {'int': 7767} |
| `chromeOtherPssKb` | {'int': 7767} |
| `chromeProcesses` | {'int': 7767} |
| `chromeProfiles` | {'int': 7767} |
| `chromeRendererMaxPssKb` | {'int': 7767} |
| `chromeRendererPssKb` | {'int': 7767} |
| `chromeRenderers` | {'int': 7767} |
| `chromeTabs` | {'int': 7767} |
| `chromeTabsProbedProfiles` | {'int': 7767} |
| `chromeUtilityPssKb` | {'int': 7767} |
| `desktopPssKb` | {'int': 7767} |
| `hostPssKb` | {'int': 7767} |
| `kind` | {'str': 7767} |
| `memAvailableKb` | {'int': 7767} |
| `memTotalKb` | {'int': 7767} |
| `otherPssKb` | {'int': 7767} |
| `processes` | {'int': 7767} |
| `pssFallbackProcesses` | {'int': 7767} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7767} |
| `boundedLogPssKb` | {'int': 7767} |
| `boxNodeOtherPssKb` | {'int': 7767} |
| `cookiePersistPssKb` | {'int': 7767} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7767} |
| `execDaemonWindowProcesses` | {'int': 7767} |
| `execDaemonWindowPssKb` | {'int': 7767} |
| `kind` | {'str': 7767} |
| `playwrightServerPssKb` | {'int': 7767} |
| `playwrightWorkerPssKb` | {'int': 7767} |
| `sandHostPssKb` | {'int': 7767} |
| `sessionSyncPssKb` | {'int': 7767} |
| `supervisorPssKb` | {'int': 7767} |
| `uaGovernorPssKb` | {'int': 7767} |
| `unrecognizedNodeProcesses` | {'int': 7767} |
| `unrecognizedNodePssKb` | {'int': 7767} |
| `webBotAuthPssKb` | {'int': 7767} |
| `windowRouterPssKb` | {'int': 7767} |
| `xfcePanelPssKb` | {'int': 7767} |
| `xvfbPssKb` | {'int': 7767} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1731} |
| `kind` | {'str': 1731} |
| `source` | {'str': 1731} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7767 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
