# sandbox_telemetry_parse — 2026-12-19 02:56:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6404845 lines=13895
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6248 |
| `process_role_sample` | 6248 |
| `store_fuse_start` | 1389 |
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
| `chromeBrowserPssKb` | {'int': 6248} |
| `chromeGpuPssKb` | {'int': 6248} |
| `chromeOtherPssKb` | {'int': 6248} |
| `chromeProcesses` | {'int': 6248} |
| `chromeProfiles` | {'int': 6248} |
| `chromeRendererMaxPssKb` | {'int': 6248} |
| `chromeRendererPssKb` | {'int': 6248} |
| `chromeRenderers` | {'int': 6248} |
| `chromeTabs` | {'int': 6248} |
| `chromeTabsProbedProfiles` | {'int': 6248} |
| `chromeUtilityPssKb` | {'int': 6248} |
| `desktopPssKb` | {'int': 6248} |
| `hostPssKb` | {'int': 6248} |
| `kind` | {'str': 6248} |
| `memAvailableKb` | {'int': 6248} |
| `memTotalKb` | {'int': 6248} |
| `otherPssKb` | {'int': 6248} |
| `processes` | {'int': 6248} |
| `pssFallbackProcesses` | {'int': 6248} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6248} |
| `boundedLogPssKb` | {'int': 6248} |
| `boxNodeOtherPssKb` | {'int': 6248} |
| `cookiePersistPssKb` | {'int': 6248} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6248} |
| `execDaemonWindowProcesses` | {'int': 6248} |
| `execDaemonWindowPssKb` | {'int': 6248} |
| `kind` | {'str': 6248} |
| `playwrightServerPssKb` | {'int': 6248} |
| `playwrightWorkerPssKb` | {'int': 6248} |
| `sandHostPssKb` | {'int': 6248} |
| `sessionSyncPssKb` | {'int': 6248} |
| `supervisorPssKb` | {'int': 6248} |
| `uaGovernorPssKb` | {'int': 6248} |
| `unrecognizedNodeProcesses` | {'int': 6248} |
| `unrecognizedNodePssKb` | {'int': 6248} |
| `webBotAuthPssKb` | {'int': 6248} |
| `windowRouterPssKb` | {'int': 6248} |
| `xfcePanelPssKb` | {'int': 6248} |
| `xvfbPssKb` | {'int': 6248} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1389} |
| `kind` | {'str': 1389} |
| `source` | {'str': 1389} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6248 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
