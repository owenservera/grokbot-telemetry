# sandbox_telemetry_parse — 2026-12-16 21:54:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4059351 lines=8840
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3958 |
| `process_role_sample` | 3958 |
| `store_fuse_start` | 914 |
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
| `chromeBrowserPssKb` | {'int': 3958} |
| `chromeGpuPssKb` | {'int': 3958} |
| `chromeOtherPssKb` | {'int': 3958} |
| `chromeProcesses` | {'int': 3958} |
| `chromeProfiles` | {'int': 3958} |
| `chromeRendererMaxPssKb` | {'int': 3958} |
| `chromeRendererPssKb` | {'int': 3958} |
| `chromeRenderers` | {'int': 3958} |
| `chromeTabs` | {'int': 3958} |
| `chromeTabsProbedProfiles` | {'int': 3958} |
| `chromeUtilityPssKb` | {'int': 3958} |
| `desktopPssKb` | {'int': 3958} |
| `hostPssKb` | {'int': 3958} |
| `kind` | {'str': 3958} |
| `memAvailableKb` | {'int': 3958} |
| `memTotalKb` | {'int': 3958} |
| `otherPssKb` | {'int': 3958} |
| `processes` | {'int': 3958} |
| `pssFallbackProcesses` | {'int': 3958} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3958} |
| `boundedLogPssKb` | {'int': 3958} |
| `boxNodeOtherPssKb` | {'int': 3958} |
| `cookiePersistPssKb` | {'int': 3958} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3958} |
| `execDaemonWindowProcesses` | {'int': 3958} |
| `execDaemonWindowPssKb` | {'int': 3958} |
| `kind` | {'str': 3958} |
| `playwrightServerPssKb` | {'int': 3958} |
| `playwrightWorkerPssKb` | {'int': 3958} |
| `sandHostPssKb` | {'int': 3958} |
| `sessionSyncPssKb` | {'int': 3958} |
| `supervisorPssKb` | {'int': 3958} |
| `uaGovernorPssKb` | {'int': 3958} |
| `unrecognizedNodeProcesses` | {'int': 3958} |
| `unrecognizedNodePssKb` | {'int': 3958} |
| `webBotAuthPssKb` | {'int': 3958} |
| `windowRouterPssKb` | {'int': 3958} |
| `xfcePanelPssKb` | {'int': 3958} |
| `xvfbPssKb` | {'int': 3958} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 914} |
| `kind` | {'str': 914} |
| `source` | {'str': 914} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3958 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
