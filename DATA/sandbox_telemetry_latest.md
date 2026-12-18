# sandbox_telemetry_parse — 2026-12-18 08:12:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5611416 lines=12173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5472 |
| `process_role_sample` | 5472 |
| `store_fuse_start` | 1219 |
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
| `chromeBrowserPssKb` | {'int': 5472} |
| `chromeGpuPssKb` | {'int': 5472} |
| `chromeOtherPssKb` | {'int': 5472} |
| `chromeProcesses` | {'int': 5472} |
| `chromeProfiles` | {'int': 5472} |
| `chromeRendererMaxPssKb` | {'int': 5472} |
| `chromeRendererPssKb` | {'int': 5472} |
| `chromeRenderers` | {'int': 5472} |
| `chromeTabs` | {'int': 5472} |
| `chromeTabsProbedProfiles` | {'int': 5472} |
| `chromeUtilityPssKb` | {'int': 5472} |
| `desktopPssKb` | {'int': 5472} |
| `hostPssKb` | {'int': 5472} |
| `kind` | {'str': 5472} |
| `memAvailableKb` | {'int': 5472} |
| `memTotalKb` | {'int': 5472} |
| `otherPssKb` | {'int': 5472} |
| `processes` | {'int': 5472} |
| `pssFallbackProcesses` | {'int': 5472} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5472} |
| `boundedLogPssKb` | {'int': 5472} |
| `boxNodeOtherPssKb` | {'int': 5472} |
| `cookiePersistPssKb` | {'int': 5472} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5472} |
| `execDaemonWindowProcesses` | {'int': 5472} |
| `execDaemonWindowPssKb` | {'int': 5472} |
| `kind` | {'str': 5472} |
| `playwrightServerPssKb` | {'int': 5472} |
| `playwrightWorkerPssKb` | {'int': 5472} |
| `sandHostPssKb` | {'int': 5472} |
| `sessionSyncPssKb` | {'int': 5472} |
| `supervisorPssKb` | {'int': 5472} |
| `uaGovernorPssKb` | {'int': 5472} |
| `unrecognizedNodeProcesses` | {'int': 5472} |
| `unrecognizedNodePssKb` | {'int': 5472} |
| `webBotAuthPssKb` | {'int': 5472} |
| `windowRouterPssKb` | {'int': 5472} |
| `xfcePanelPssKb` | {'int': 5472} |
| `xvfbPssKb` | {'int': 5472} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1219} |
| `kind` | {'str': 1219} |
| `source` | {'str': 1219} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5472 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
