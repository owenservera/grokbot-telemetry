# sandbox_telemetry_parse — 2026-12-19 02:48:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6395717 lines=13876
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6239 |
| `process_role_sample` | 6239 |
| `store_fuse_start` | 1388 |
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
| `chromeBrowserPssKb` | {'int': 6239} |
| `chromeGpuPssKb` | {'int': 6239} |
| `chromeOtherPssKb` | {'int': 6239} |
| `chromeProcesses` | {'int': 6239} |
| `chromeProfiles` | {'int': 6239} |
| `chromeRendererMaxPssKb` | {'int': 6239} |
| `chromeRendererPssKb` | {'int': 6239} |
| `chromeRenderers` | {'int': 6239} |
| `chromeTabs` | {'int': 6239} |
| `chromeTabsProbedProfiles` | {'int': 6239} |
| `chromeUtilityPssKb` | {'int': 6239} |
| `desktopPssKb` | {'int': 6239} |
| `hostPssKb` | {'int': 6239} |
| `kind` | {'str': 6239} |
| `memAvailableKb` | {'int': 6239} |
| `memTotalKb` | {'int': 6239} |
| `otherPssKb` | {'int': 6239} |
| `processes` | {'int': 6239} |
| `pssFallbackProcesses` | {'int': 6239} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6239} |
| `boundedLogPssKb` | {'int': 6239} |
| `boxNodeOtherPssKb` | {'int': 6239} |
| `cookiePersistPssKb` | {'int': 6239} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6239} |
| `execDaemonWindowProcesses` | {'int': 6239} |
| `execDaemonWindowPssKb` | {'int': 6239} |
| `kind` | {'str': 6239} |
| `playwrightServerPssKb` | {'int': 6239} |
| `playwrightWorkerPssKb` | {'int': 6239} |
| `sandHostPssKb` | {'int': 6239} |
| `sessionSyncPssKb` | {'int': 6239} |
| `supervisorPssKb` | {'int': 6239} |
| `uaGovernorPssKb` | {'int': 6239} |
| `unrecognizedNodeProcesses` | {'int': 6239} |
| `unrecognizedNodePssKb` | {'int': 6239} |
| `webBotAuthPssKb` | {'int': 6239} |
| `windowRouterPssKb` | {'int': 6239} |
| `xfcePanelPssKb` | {'int': 6239} |
| `xvfbPssKb` | {'int': 6239} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1388} |
| `kind` | {'str': 1388} |
| `source` | {'str': 1388} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6239 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
