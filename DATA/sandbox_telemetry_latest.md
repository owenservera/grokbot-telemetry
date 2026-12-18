# sandbox_telemetry_parse — 2026-12-18 18:33:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6041398 lines=13111
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5892 |
| `process_role_sample` | 5892 |
| `store_fuse_start` | 1317 |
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
| `chromeBrowserPssKb` | {'int': 5892} |
| `chromeGpuPssKb` | {'int': 5892} |
| `chromeOtherPssKb` | {'int': 5892} |
| `chromeProcesses` | {'int': 5892} |
| `chromeProfiles` | {'int': 5892} |
| `chromeRendererMaxPssKb` | {'int': 5892} |
| `chromeRendererPssKb` | {'int': 5892} |
| `chromeRenderers` | {'int': 5892} |
| `chromeTabs` | {'int': 5892} |
| `chromeTabsProbedProfiles` | {'int': 5892} |
| `chromeUtilityPssKb` | {'int': 5892} |
| `desktopPssKb` | {'int': 5892} |
| `hostPssKb` | {'int': 5892} |
| `kind` | {'str': 5892} |
| `memAvailableKb` | {'int': 5892} |
| `memTotalKb` | {'int': 5892} |
| `otherPssKb` | {'int': 5892} |
| `processes` | {'int': 5892} |
| `pssFallbackProcesses` | {'int': 5892} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5892} |
| `boundedLogPssKb` | {'int': 5892} |
| `boxNodeOtherPssKb` | {'int': 5892} |
| `cookiePersistPssKb` | {'int': 5892} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5892} |
| `execDaemonWindowProcesses` | {'int': 5892} |
| `execDaemonWindowPssKb` | {'int': 5892} |
| `kind` | {'str': 5892} |
| `playwrightServerPssKb` | {'int': 5892} |
| `playwrightWorkerPssKb` | {'int': 5892} |
| `sandHostPssKb` | {'int': 5892} |
| `sessionSyncPssKb` | {'int': 5892} |
| `supervisorPssKb` | {'int': 5892} |
| `uaGovernorPssKb` | {'int': 5892} |
| `unrecognizedNodeProcesses` | {'int': 5892} |
| `unrecognizedNodePssKb` | {'int': 5892} |
| `webBotAuthPssKb` | {'int': 5892} |
| `windowRouterPssKb` | {'int': 5892} |
| `xfcePanelPssKb` | {'int': 5892} |
| `xvfbPssKb` | {'int': 5892} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1317} |
| `kind` | {'str': 1317} |
| `source` | {'str': 1317} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5892 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
