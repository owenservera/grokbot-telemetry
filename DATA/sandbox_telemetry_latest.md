# sandbox_telemetry_parse — 2026-12-19 03:02:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6407937 lines=13902
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6251 |
| `process_role_sample` | 6251 |
| `store_fuse_start` | 1390 |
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
| `chromeBrowserPssKb` | {'int': 6251} |
| `chromeGpuPssKb` | {'int': 6251} |
| `chromeOtherPssKb` | {'int': 6251} |
| `chromeProcesses` | {'int': 6251} |
| `chromeProfiles` | {'int': 6251} |
| `chromeRendererMaxPssKb` | {'int': 6251} |
| `chromeRendererPssKb` | {'int': 6251} |
| `chromeRenderers` | {'int': 6251} |
| `chromeTabs` | {'int': 6251} |
| `chromeTabsProbedProfiles` | {'int': 6251} |
| `chromeUtilityPssKb` | {'int': 6251} |
| `desktopPssKb` | {'int': 6251} |
| `hostPssKb` | {'int': 6251} |
| `kind` | {'str': 6251} |
| `memAvailableKb` | {'int': 6251} |
| `memTotalKb` | {'int': 6251} |
| `otherPssKb` | {'int': 6251} |
| `processes` | {'int': 6251} |
| `pssFallbackProcesses` | {'int': 6251} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6251} |
| `boundedLogPssKb` | {'int': 6251} |
| `boxNodeOtherPssKb` | {'int': 6251} |
| `cookiePersistPssKb` | {'int': 6251} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6251} |
| `execDaemonWindowProcesses` | {'int': 6251} |
| `execDaemonWindowPssKb` | {'int': 6251} |
| `kind` | {'str': 6251} |
| `playwrightServerPssKb` | {'int': 6251} |
| `playwrightWorkerPssKb` | {'int': 6251} |
| `sandHostPssKb` | {'int': 6251} |
| `sessionSyncPssKb` | {'int': 6251} |
| `supervisorPssKb` | {'int': 6251} |
| `uaGovernorPssKb` | {'int': 6251} |
| `unrecognizedNodeProcesses` | {'int': 6251} |
| `unrecognizedNodePssKb` | {'int': 6251} |
| `webBotAuthPssKb` | {'int': 6251} |
| `windowRouterPssKb` | {'int': 6251} |
| `xfcePanelPssKb` | {'int': 6251} |
| `xvfbPssKb` | {'int': 6251} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1390} |
| `kind` | {'str': 1390} |
| `source` | {'str': 1390} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6251 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
