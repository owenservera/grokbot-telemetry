# sandbox_telemetry_parse — 2026-12-22 12:39:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7559750 lines=16400
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7376 |
| `process_role_sample` | 7376 |
| `store_fuse_start` | 1636 |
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
| `chromeBrowserPssKb` | {'int': 7376} |
| `chromeGpuPssKb` | {'int': 7376} |
| `chromeOtherPssKb` | {'int': 7376} |
| `chromeProcesses` | {'int': 7376} |
| `chromeProfiles` | {'int': 7376} |
| `chromeRendererMaxPssKb` | {'int': 7376} |
| `chromeRendererPssKb` | {'int': 7376} |
| `chromeRenderers` | {'int': 7376} |
| `chromeTabs` | {'int': 7376} |
| `chromeTabsProbedProfiles` | {'int': 7376} |
| `chromeUtilityPssKb` | {'int': 7376} |
| `desktopPssKb` | {'int': 7376} |
| `hostPssKb` | {'int': 7376} |
| `kind` | {'str': 7376} |
| `memAvailableKb` | {'int': 7376} |
| `memTotalKb` | {'int': 7376} |
| `otherPssKb` | {'int': 7376} |
| `processes` | {'int': 7376} |
| `pssFallbackProcesses` | {'int': 7376} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7376} |
| `boundedLogPssKb` | {'int': 7376} |
| `boxNodeOtherPssKb` | {'int': 7376} |
| `cookiePersistPssKb` | {'int': 7376} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7376} |
| `execDaemonWindowProcesses` | {'int': 7376} |
| `execDaemonWindowPssKb` | {'int': 7376} |
| `kind` | {'str': 7376} |
| `playwrightServerPssKb` | {'int': 7376} |
| `playwrightWorkerPssKb` | {'int': 7376} |
| `sandHostPssKb` | {'int': 7376} |
| `sessionSyncPssKb` | {'int': 7376} |
| `supervisorPssKb` | {'int': 7376} |
| `uaGovernorPssKb` | {'int': 7376} |
| `unrecognizedNodeProcesses` | {'int': 7376} |
| `unrecognizedNodePssKb` | {'int': 7376} |
| `webBotAuthPssKb` | {'int': 7376} |
| `windowRouterPssKb` | {'int': 7376} |
| `xfcePanelPssKb` | {'int': 7376} |
| `xvfbPssKb` | {'int': 7376} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1636} |
| `kind` | {'str': 1636} |
| `source` | {'str': 1636} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7376 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
