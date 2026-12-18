# sandbox_telemetry_parse — 2026-12-18 09:28:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5669493 lines=12297
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5529 |
| `process_role_sample` | 5529 |
| `store_fuse_start` | 1229 |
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
| `chromeBrowserPssKb` | {'int': 5529} |
| `chromeGpuPssKb` | {'int': 5529} |
| `chromeOtherPssKb` | {'int': 5529} |
| `chromeProcesses` | {'int': 5529} |
| `chromeProfiles` | {'int': 5529} |
| `chromeRendererMaxPssKb` | {'int': 5529} |
| `chromeRendererPssKb` | {'int': 5529} |
| `chromeRenderers` | {'int': 5529} |
| `chromeTabs` | {'int': 5529} |
| `chromeTabsProbedProfiles` | {'int': 5529} |
| `chromeUtilityPssKb` | {'int': 5529} |
| `desktopPssKb` | {'int': 5529} |
| `hostPssKb` | {'int': 5529} |
| `kind` | {'str': 5529} |
| `memAvailableKb` | {'int': 5529} |
| `memTotalKb` | {'int': 5529} |
| `otherPssKb` | {'int': 5529} |
| `processes` | {'int': 5529} |
| `pssFallbackProcesses` | {'int': 5529} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5529} |
| `boundedLogPssKb` | {'int': 5529} |
| `boxNodeOtherPssKb` | {'int': 5529} |
| `cookiePersistPssKb` | {'int': 5529} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5529} |
| `execDaemonWindowProcesses` | {'int': 5529} |
| `execDaemonWindowPssKb` | {'int': 5529} |
| `kind` | {'str': 5529} |
| `playwrightServerPssKb` | {'int': 5529} |
| `playwrightWorkerPssKb` | {'int': 5529} |
| `sandHostPssKb` | {'int': 5529} |
| `sessionSyncPssKb` | {'int': 5529} |
| `supervisorPssKb` | {'int': 5529} |
| `uaGovernorPssKb` | {'int': 5529} |
| `unrecognizedNodeProcesses` | {'int': 5529} |
| `unrecognizedNodePssKb` | {'int': 5529} |
| `webBotAuthPssKb` | {'int': 5529} |
| `windowRouterPssKb` | {'int': 5529} |
| `xfcePanelPssKb` | {'int': 5529} |
| `xvfbPssKb` | {'int': 5529} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1229} |
| `kind` | {'str': 1229} |
| `source` | {'str': 1229} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5529 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
