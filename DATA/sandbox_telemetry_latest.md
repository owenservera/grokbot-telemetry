# sandbox_telemetry_parse — 2026-12-18 05:37:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5500929 lines=11932
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5364 |
| `process_role_sample` | 5364 |
| `store_fuse_start` | 1194 |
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
| `chromeBrowserPssKb` | {'int': 5364} |
| `chromeGpuPssKb` | {'int': 5364} |
| `chromeOtherPssKb` | {'int': 5364} |
| `chromeProcesses` | {'int': 5364} |
| `chromeProfiles` | {'int': 5364} |
| `chromeRendererMaxPssKb` | {'int': 5364} |
| `chromeRendererPssKb` | {'int': 5364} |
| `chromeRenderers` | {'int': 5364} |
| `chromeTabs` | {'int': 5364} |
| `chromeTabsProbedProfiles` | {'int': 5364} |
| `chromeUtilityPssKb` | {'int': 5364} |
| `desktopPssKb` | {'int': 5364} |
| `hostPssKb` | {'int': 5364} |
| `kind` | {'str': 5364} |
| `memAvailableKb` | {'int': 5364} |
| `memTotalKb` | {'int': 5364} |
| `otherPssKb` | {'int': 5364} |
| `processes` | {'int': 5364} |
| `pssFallbackProcesses` | {'int': 5364} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5364} |
| `boundedLogPssKb` | {'int': 5364} |
| `boxNodeOtherPssKb` | {'int': 5364} |
| `cookiePersistPssKb` | {'int': 5364} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5364} |
| `execDaemonWindowProcesses` | {'int': 5364} |
| `execDaemonWindowPssKb` | {'int': 5364} |
| `kind` | {'str': 5364} |
| `playwrightServerPssKb` | {'int': 5364} |
| `playwrightWorkerPssKb` | {'int': 5364} |
| `sandHostPssKb` | {'int': 5364} |
| `sessionSyncPssKb` | {'int': 5364} |
| `supervisorPssKb` | {'int': 5364} |
| `uaGovernorPssKb` | {'int': 5364} |
| `unrecognizedNodeProcesses` | {'int': 5364} |
| `unrecognizedNodePssKb` | {'int': 5364} |
| `webBotAuthPssKb` | {'int': 5364} |
| `windowRouterPssKb` | {'int': 5364} |
| `xfcePanelPssKb` | {'int': 5364} |
| `xvfbPssKb` | {'int': 5364} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1194} |
| `kind` | {'str': 1194} |
| `source` | {'str': 1194} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5364 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
