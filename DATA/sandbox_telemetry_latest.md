# sandbox_telemetry_parse — 2026-12-17 10:49:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4654325 lines=10113
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4538 |
| `process_role_sample` | 4538 |
| `store_fuse_start` | 1027 |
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
| `chromeBrowserPssKb` | {'int': 4538} |
| `chromeGpuPssKb` | {'int': 4538} |
| `chromeOtherPssKb` | {'int': 4538} |
| `chromeProcesses` | {'int': 4538} |
| `chromeProfiles` | {'int': 4538} |
| `chromeRendererMaxPssKb` | {'int': 4538} |
| `chromeRendererPssKb` | {'int': 4538} |
| `chromeRenderers` | {'int': 4538} |
| `chromeTabs` | {'int': 4538} |
| `chromeTabsProbedProfiles` | {'int': 4538} |
| `chromeUtilityPssKb` | {'int': 4538} |
| `desktopPssKb` | {'int': 4538} |
| `hostPssKb` | {'int': 4538} |
| `kind` | {'str': 4538} |
| `memAvailableKb` | {'int': 4538} |
| `memTotalKb` | {'int': 4538} |
| `otherPssKb` | {'int': 4538} |
| `processes` | {'int': 4538} |
| `pssFallbackProcesses` | {'int': 4538} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4538} |
| `boundedLogPssKb` | {'int': 4538} |
| `boxNodeOtherPssKb` | {'int': 4538} |
| `cookiePersistPssKb` | {'int': 4538} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4538} |
| `execDaemonWindowProcesses` | {'int': 4538} |
| `execDaemonWindowPssKb` | {'int': 4538} |
| `kind` | {'str': 4538} |
| `playwrightServerPssKb` | {'int': 4538} |
| `playwrightWorkerPssKb` | {'int': 4538} |
| `sandHostPssKb` | {'int': 4538} |
| `sessionSyncPssKb` | {'int': 4538} |
| `supervisorPssKb` | {'int': 4538} |
| `uaGovernorPssKb` | {'int': 4538} |
| `unrecognizedNodeProcesses` | {'int': 4538} |
| `unrecognizedNodePssKb` | {'int': 4538} |
| `webBotAuthPssKb` | {'int': 4538} |
| `windowRouterPssKb` | {'int': 4538} |
| `xfcePanelPssKb` | {'int': 4538} |
| `xvfbPssKb` | {'int': 4538} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1027} |
| `kind` | {'str': 1027} |
| `source` | {'str': 1027} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4538 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
