# sandbox_telemetry_parse — 2026-12-17 00:39:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4189501 lines=9117
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4085 |
| `process_role_sample` | 4085 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4085} |
| `chromeGpuPssKb` | {'int': 4085} |
| `chromeOtherPssKb` | {'int': 4085} |
| `chromeProcesses` | {'int': 4085} |
| `chromeProfiles` | {'int': 4085} |
| `chromeRendererMaxPssKb` | {'int': 4085} |
| `chromeRendererPssKb` | {'int': 4085} |
| `chromeRenderers` | {'int': 4085} |
| `chromeTabs` | {'int': 4085} |
| `chromeTabsProbedProfiles` | {'int': 4085} |
| `chromeUtilityPssKb` | {'int': 4085} |
| `desktopPssKb` | {'int': 4085} |
| `hostPssKb` | {'int': 4085} |
| `kind` | {'str': 4085} |
| `memAvailableKb` | {'int': 4085} |
| `memTotalKb` | {'int': 4085} |
| `otherPssKb` | {'int': 4085} |
| `processes` | {'int': 4085} |
| `pssFallbackProcesses` | {'int': 4085} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4085} |
| `boundedLogPssKb` | {'int': 4085} |
| `boxNodeOtherPssKb` | {'int': 4085} |
| `cookiePersistPssKb` | {'int': 4085} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4085} |
| `execDaemonWindowProcesses` | {'int': 4085} |
| `execDaemonWindowPssKb` | {'int': 4085} |
| `kind` | {'str': 4085} |
| `playwrightServerPssKb` | {'int': 4085} |
| `playwrightWorkerPssKb` | {'int': 4085} |
| `sandHostPssKb` | {'int': 4085} |
| `sessionSyncPssKb` | {'int': 4085} |
| `supervisorPssKb` | {'int': 4085} |
| `uaGovernorPssKb` | {'int': 4085} |
| `unrecognizedNodeProcesses` | {'int': 4085} |
| `unrecognizedNodePssKb` | {'int': 4085} |
| `webBotAuthPssKb` | {'int': 4085} |
| `windowRouterPssKb` | {'int': 4085} |
| `xfcePanelPssKb` | {'int': 4085} |
| `xvfbPssKb` | {'int': 4085} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4085 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
