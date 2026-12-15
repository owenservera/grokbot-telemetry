# sandbox_telemetry_parse — 2026-12-15 02:38:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2168571 lines=4764
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2117 |
| `process_role_sample` | 2117 |
| `store_fuse_start` | 522 |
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
| `chromeBrowserPssKb` | {'int': 2117} |
| `chromeGpuPssKb` | {'int': 2117} |
| `chromeOtherPssKb` | {'int': 2117} |
| `chromeProcesses` | {'int': 2117} |
| `chromeProfiles` | {'int': 2117} |
| `chromeRendererMaxPssKb` | {'int': 2117} |
| `chromeRendererPssKb` | {'int': 2117} |
| `chromeRenderers` | {'int': 2117} |
| `chromeTabs` | {'int': 2117} |
| `chromeTabsProbedProfiles` | {'int': 2117} |
| `chromeUtilityPssKb` | {'int': 2117} |
| `desktopPssKb` | {'int': 2117} |
| `hostPssKb` | {'int': 2117} |
| `kind` | {'str': 2117} |
| `memAvailableKb` | {'int': 2117} |
| `memTotalKb` | {'int': 2117} |
| `otherPssKb` | {'int': 2117} |
| `processes` | {'int': 2117} |
| `pssFallbackProcesses` | {'int': 2117} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2117} |
| `boundedLogPssKb` | {'int': 2117} |
| `boxNodeOtherPssKb` | {'int': 2117} |
| `cookiePersistPssKb` | {'int': 2117} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2117} |
| `execDaemonWindowProcesses` | {'int': 2117} |
| `execDaemonWindowPssKb` | {'int': 2117} |
| `kind` | {'str': 2117} |
| `playwrightServerPssKb` | {'int': 2117} |
| `playwrightWorkerPssKb` | {'int': 2117} |
| `sandHostPssKb` | {'int': 2117} |
| `sessionSyncPssKb` | {'int': 2117} |
| `supervisorPssKb` | {'int': 2117} |
| `uaGovernorPssKb` | {'int': 2117} |
| `unrecognizedNodeProcesses` | {'int': 2117} |
| `unrecognizedNodePssKb` | {'int': 2117} |
| `webBotAuthPssKb` | {'int': 2117} |
| `windowRouterPssKb` | {'int': 2117} |
| `xfcePanelPssKb` | {'int': 2117} |
| `xvfbPssKb` | {'int': 2117} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 522} |
| `kind` | {'str': 522} |
| `source` | {'str': 522} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2117 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
