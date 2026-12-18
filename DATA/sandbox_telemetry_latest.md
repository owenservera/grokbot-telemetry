# sandbox_telemetry_parse — 2026-12-18 04:24:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5447952 lines=11819
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5312 |
| `process_role_sample` | 5312 |
| `store_fuse_start` | 1185 |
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
| `chromeBrowserPssKb` | {'int': 5312} |
| `chromeGpuPssKb` | {'int': 5312} |
| `chromeOtherPssKb` | {'int': 5312} |
| `chromeProcesses` | {'int': 5312} |
| `chromeProfiles` | {'int': 5312} |
| `chromeRendererMaxPssKb` | {'int': 5312} |
| `chromeRendererPssKb` | {'int': 5312} |
| `chromeRenderers` | {'int': 5312} |
| `chromeTabs` | {'int': 5312} |
| `chromeTabsProbedProfiles` | {'int': 5312} |
| `chromeUtilityPssKb` | {'int': 5312} |
| `desktopPssKb` | {'int': 5312} |
| `hostPssKb` | {'int': 5312} |
| `kind` | {'str': 5312} |
| `memAvailableKb` | {'int': 5312} |
| `memTotalKb` | {'int': 5312} |
| `otherPssKb` | {'int': 5312} |
| `processes` | {'int': 5312} |
| `pssFallbackProcesses` | {'int': 5312} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5312} |
| `boundedLogPssKb` | {'int': 5312} |
| `boxNodeOtherPssKb` | {'int': 5312} |
| `cookiePersistPssKb` | {'int': 5312} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5312} |
| `execDaemonWindowProcesses` | {'int': 5312} |
| `execDaemonWindowPssKb` | {'int': 5312} |
| `kind` | {'str': 5312} |
| `playwrightServerPssKb` | {'int': 5312} |
| `playwrightWorkerPssKb` | {'int': 5312} |
| `sandHostPssKb` | {'int': 5312} |
| `sessionSyncPssKb` | {'int': 5312} |
| `supervisorPssKb` | {'int': 5312} |
| `uaGovernorPssKb` | {'int': 5312} |
| `unrecognizedNodeProcesses` | {'int': 5312} |
| `unrecognizedNodePssKb` | {'int': 5312} |
| `webBotAuthPssKb` | {'int': 5312} |
| `windowRouterPssKb` | {'int': 5312} |
| `xfcePanelPssKb` | {'int': 5312} |
| `xvfbPssKb` | {'int': 5312} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1185} |
| `kind` | {'str': 1185} |
| `source` | {'str': 1185} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5312 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
