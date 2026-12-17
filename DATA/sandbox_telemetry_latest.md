# sandbox_telemetry_parse — 2026-12-17 03:40:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4326026 lines=9410
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4218 |
| `process_role_sample` | 4218 |
| `store_fuse_start` | 964 |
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
| `chromeBrowserPssKb` | {'int': 4218} |
| `chromeGpuPssKb` | {'int': 4218} |
| `chromeOtherPssKb` | {'int': 4218} |
| `chromeProcesses` | {'int': 4218} |
| `chromeProfiles` | {'int': 4218} |
| `chromeRendererMaxPssKb` | {'int': 4218} |
| `chromeRendererPssKb` | {'int': 4218} |
| `chromeRenderers` | {'int': 4218} |
| `chromeTabs` | {'int': 4218} |
| `chromeTabsProbedProfiles` | {'int': 4218} |
| `chromeUtilityPssKb` | {'int': 4218} |
| `desktopPssKb` | {'int': 4218} |
| `hostPssKb` | {'int': 4218} |
| `kind` | {'str': 4218} |
| `memAvailableKb` | {'int': 4218} |
| `memTotalKb` | {'int': 4218} |
| `otherPssKb` | {'int': 4218} |
| `processes` | {'int': 4218} |
| `pssFallbackProcesses` | {'int': 4218} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4218} |
| `boundedLogPssKb` | {'int': 4218} |
| `boxNodeOtherPssKb` | {'int': 4218} |
| `cookiePersistPssKb` | {'int': 4218} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4218} |
| `execDaemonWindowProcesses` | {'int': 4218} |
| `execDaemonWindowPssKb` | {'int': 4218} |
| `kind` | {'str': 4218} |
| `playwrightServerPssKb` | {'int': 4218} |
| `playwrightWorkerPssKb` | {'int': 4218} |
| `sandHostPssKb` | {'int': 4218} |
| `sessionSyncPssKb` | {'int': 4218} |
| `supervisorPssKb` | {'int': 4218} |
| `uaGovernorPssKb` | {'int': 4218} |
| `unrecognizedNodeProcesses` | {'int': 4218} |
| `unrecognizedNodePssKb` | {'int': 4218} |
| `webBotAuthPssKb` | {'int': 4218} |
| `windowRouterPssKb` | {'int': 4218} |
| `xfcePanelPssKb` | {'int': 4218} |
| `xvfbPssKb` | {'int': 4218} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 964} |
| `kind` | {'str': 964} |
| `source` | {'str': 964} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4218 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
