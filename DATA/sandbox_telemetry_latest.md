# sandbox_telemetry_parse — 2026-12-17 16:30:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4920222 lines=10685
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4797 |
| `process_role_sample` | 4797 |
| `store_fuse_start` | 1081 |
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
| `chromeBrowserPssKb` | {'int': 4797} |
| `chromeGpuPssKb` | {'int': 4797} |
| `chromeOtherPssKb` | {'int': 4797} |
| `chromeProcesses` | {'int': 4797} |
| `chromeProfiles` | {'int': 4797} |
| `chromeRendererMaxPssKb` | {'int': 4797} |
| `chromeRendererPssKb` | {'int': 4797} |
| `chromeRenderers` | {'int': 4797} |
| `chromeTabs` | {'int': 4797} |
| `chromeTabsProbedProfiles` | {'int': 4797} |
| `chromeUtilityPssKb` | {'int': 4797} |
| `desktopPssKb` | {'int': 4797} |
| `hostPssKb` | {'int': 4797} |
| `kind` | {'str': 4797} |
| `memAvailableKb` | {'int': 4797} |
| `memTotalKb` | {'int': 4797} |
| `otherPssKb` | {'int': 4797} |
| `processes` | {'int': 4797} |
| `pssFallbackProcesses` | {'int': 4797} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4797} |
| `boundedLogPssKb` | {'int': 4797} |
| `boxNodeOtherPssKb` | {'int': 4797} |
| `cookiePersistPssKb` | {'int': 4797} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4797} |
| `execDaemonWindowProcesses` | {'int': 4797} |
| `execDaemonWindowPssKb` | {'int': 4797} |
| `kind` | {'str': 4797} |
| `playwrightServerPssKb` | {'int': 4797} |
| `playwrightWorkerPssKb` | {'int': 4797} |
| `sandHostPssKb` | {'int': 4797} |
| `sessionSyncPssKb` | {'int': 4797} |
| `supervisorPssKb` | {'int': 4797} |
| `uaGovernorPssKb` | {'int': 4797} |
| `unrecognizedNodeProcesses` | {'int': 4797} |
| `unrecognizedNodePssKb` | {'int': 4797} |
| `webBotAuthPssKb` | {'int': 4797} |
| `windowRouterPssKb` | {'int': 4797} |
| `xfcePanelPssKb` | {'int': 4797} |
| `xvfbPssKb` | {'int': 4797} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1081} |
| `kind` | {'str': 1081} |
| `source` | {'str': 1081} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4797 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
