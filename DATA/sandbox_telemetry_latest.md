# sandbox_telemetry_parse — 2026-12-18 20:38:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6122133 lines=13286
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5971 |
| `process_role_sample` | 5971 |
| `store_fuse_start` | 1334 |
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
| `chromeBrowserPssKb` | {'int': 5971} |
| `chromeGpuPssKb` | {'int': 5971} |
| `chromeOtherPssKb` | {'int': 5971} |
| `chromeProcesses` | {'int': 5971} |
| `chromeProfiles` | {'int': 5971} |
| `chromeRendererMaxPssKb` | {'int': 5971} |
| `chromeRendererPssKb` | {'int': 5971} |
| `chromeRenderers` | {'int': 5971} |
| `chromeTabs` | {'int': 5971} |
| `chromeTabsProbedProfiles` | {'int': 5971} |
| `chromeUtilityPssKb` | {'int': 5971} |
| `desktopPssKb` | {'int': 5971} |
| `hostPssKb` | {'int': 5971} |
| `kind` | {'str': 5971} |
| `memAvailableKb` | {'int': 5971} |
| `memTotalKb` | {'int': 5971} |
| `otherPssKb` | {'int': 5971} |
| `processes` | {'int': 5971} |
| `pssFallbackProcesses` | {'int': 5971} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5971} |
| `boundedLogPssKb` | {'int': 5971} |
| `boxNodeOtherPssKb` | {'int': 5971} |
| `cookiePersistPssKb` | {'int': 5971} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5971} |
| `execDaemonWindowProcesses` | {'int': 5971} |
| `execDaemonWindowPssKb` | {'int': 5971} |
| `kind` | {'str': 5971} |
| `playwrightServerPssKb` | {'int': 5971} |
| `playwrightWorkerPssKb` | {'int': 5971} |
| `sandHostPssKb` | {'int': 5971} |
| `sessionSyncPssKb` | {'int': 5971} |
| `supervisorPssKb` | {'int': 5971} |
| `uaGovernorPssKb` | {'int': 5971} |
| `unrecognizedNodeProcesses` | {'int': 5971} |
| `unrecognizedNodePssKb` | {'int': 5971} |
| `webBotAuthPssKb` | {'int': 5971} |
| `windowRouterPssKb` | {'int': 5971} |
| `xfcePanelPssKb` | {'int': 5971} |
| `xvfbPssKb` | {'int': 5971} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1334} |
| `kind` | {'str': 1334} |
| `source` | {'str': 1334} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5971 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
