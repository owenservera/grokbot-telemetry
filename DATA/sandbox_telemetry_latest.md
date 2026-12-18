# sandbox_telemetry_parse — 2026-12-18 07:15:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5569583 lines=12083
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5431 |
| `process_role_sample` | 5431 |
| `store_fuse_start` | 1211 |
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
| `chromeBrowserPssKb` | {'int': 5431} |
| `chromeGpuPssKb` | {'int': 5431} |
| `chromeOtherPssKb` | {'int': 5431} |
| `chromeProcesses` | {'int': 5431} |
| `chromeProfiles` | {'int': 5431} |
| `chromeRendererMaxPssKb` | {'int': 5431} |
| `chromeRendererPssKb` | {'int': 5431} |
| `chromeRenderers` | {'int': 5431} |
| `chromeTabs` | {'int': 5431} |
| `chromeTabsProbedProfiles` | {'int': 5431} |
| `chromeUtilityPssKb` | {'int': 5431} |
| `desktopPssKb` | {'int': 5431} |
| `hostPssKb` | {'int': 5431} |
| `kind` | {'str': 5431} |
| `memAvailableKb` | {'int': 5431} |
| `memTotalKb` | {'int': 5431} |
| `otherPssKb` | {'int': 5431} |
| `processes` | {'int': 5431} |
| `pssFallbackProcesses` | {'int': 5431} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5431} |
| `boundedLogPssKb` | {'int': 5431} |
| `boxNodeOtherPssKb` | {'int': 5431} |
| `cookiePersistPssKb` | {'int': 5431} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5431} |
| `execDaemonWindowProcesses` | {'int': 5431} |
| `execDaemonWindowPssKb` | {'int': 5431} |
| `kind` | {'str': 5431} |
| `playwrightServerPssKb` | {'int': 5431} |
| `playwrightWorkerPssKb` | {'int': 5431} |
| `sandHostPssKb` | {'int': 5431} |
| `sessionSyncPssKb` | {'int': 5431} |
| `supervisorPssKb` | {'int': 5431} |
| `uaGovernorPssKb` | {'int': 5431} |
| `unrecognizedNodeProcesses` | {'int': 5431} |
| `unrecognizedNodePssKb` | {'int': 5431} |
| `webBotAuthPssKb` | {'int': 5431} |
| `windowRouterPssKb` | {'int': 5431} |
| `xfcePanelPssKb` | {'int': 5431} |
| `xvfbPssKb` | {'int': 5431} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1211} |
| `kind` | {'str': 1211} |
| `source` | {'str': 1211} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5431 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
