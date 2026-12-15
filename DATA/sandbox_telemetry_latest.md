# sandbox_telemetry_parse — 2026-12-15 02:34:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2164531 lines=4756
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2113 |
| `process_role_sample` | 2113 |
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
| `chromeBrowserPssKb` | {'int': 2113} |
| `chromeGpuPssKb` | {'int': 2113} |
| `chromeOtherPssKb` | {'int': 2113} |
| `chromeProcesses` | {'int': 2113} |
| `chromeProfiles` | {'int': 2113} |
| `chromeRendererMaxPssKb` | {'int': 2113} |
| `chromeRendererPssKb` | {'int': 2113} |
| `chromeRenderers` | {'int': 2113} |
| `chromeTabs` | {'int': 2113} |
| `chromeTabsProbedProfiles` | {'int': 2113} |
| `chromeUtilityPssKb` | {'int': 2113} |
| `desktopPssKb` | {'int': 2113} |
| `hostPssKb` | {'int': 2113} |
| `kind` | {'str': 2113} |
| `memAvailableKb` | {'int': 2113} |
| `memTotalKb` | {'int': 2113} |
| `otherPssKb` | {'int': 2113} |
| `processes` | {'int': 2113} |
| `pssFallbackProcesses` | {'int': 2113} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2113} |
| `boundedLogPssKb` | {'int': 2113} |
| `boxNodeOtherPssKb` | {'int': 2113} |
| `cookiePersistPssKb` | {'int': 2113} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2113} |
| `execDaemonWindowProcesses` | {'int': 2113} |
| `execDaemonWindowPssKb` | {'int': 2113} |
| `kind` | {'str': 2113} |
| `playwrightServerPssKb` | {'int': 2113} |
| `playwrightWorkerPssKb` | {'int': 2113} |
| `sandHostPssKb` | {'int': 2113} |
| `sessionSyncPssKb` | {'int': 2113} |
| `supervisorPssKb` | {'int': 2113} |
| `uaGovernorPssKb` | {'int': 2113} |
| `unrecognizedNodeProcesses` | {'int': 2113} |
| `unrecognizedNodePssKb` | {'int': 2113} |
| `webBotAuthPssKb` | {'int': 2113} |
| `windowRouterPssKb` | {'int': 2113} |
| `xfcePanelPssKb` | {'int': 2113} |
| `xvfbPssKb` | {'int': 2113} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 522} |
| `kind` | {'str': 522} |
| `source` | {'str': 522} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2113 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
