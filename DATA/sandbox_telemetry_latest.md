# sandbox_telemetry_parse — 2026-12-16 11:00:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3557503 lines=7776
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3468 |
| `process_role_sample` | 3468 |
| `store_fuse_start` | 830 |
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
| `chromeBrowserPssKb` | {'int': 3468} |
| `chromeGpuPssKb` | {'int': 3468} |
| `chromeOtherPssKb` | {'int': 3468} |
| `chromeProcesses` | {'int': 3468} |
| `chromeProfiles` | {'int': 3468} |
| `chromeRendererMaxPssKb` | {'int': 3468} |
| `chromeRendererPssKb` | {'int': 3468} |
| `chromeRenderers` | {'int': 3468} |
| `chromeTabs` | {'int': 3468} |
| `chromeTabsProbedProfiles` | {'int': 3468} |
| `chromeUtilityPssKb` | {'int': 3468} |
| `desktopPssKb` | {'int': 3468} |
| `hostPssKb` | {'int': 3468} |
| `kind` | {'str': 3468} |
| `memAvailableKb` | {'int': 3468} |
| `memTotalKb` | {'int': 3468} |
| `otherPssKb` | {'int': 3468} |
| `processes` | {'int': 3468} |
| `pssFallbackProcesses` | {'int': 3468} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3468} |
| `boundedLogPssKb` | {'int': 3468} |
| `boxNodeOtherPssKb` | {'int': 3468} |
| `cookiePersistPssKb` | {'int': 3468} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3468} |
| `execDaemonWindowProcesses` | {'int': 3468} |
| `execDaemonWindowPssKb` | {'int': 3468} |
| `kind` | {'str': 3468} |
| `playwrightServerPssKb` | {'int': 3468} |
| `playwrightWorkerPssKb` | {'int': 3468} |
| `sandHostPssKb` | {'int': 3468} |
| `sessionSyncPssKb` | {'int': 3468} |
| `supervisorPssKb` | {'int': 3468} |
| `uaGovernorPssKb` | {'int': 3468} |
| `unrecognizedNodeProcesses` | {'int': 3468} |
| `unrecognizedNodePssKb` | {'int': 3468} |
| `webBotAuthPssKb` | {'int': 3468} |
| `windowRouterPssKb` | {'int': 3468} |
| `xfcePanelPssKb` | {'int': 3468} |
| `xvfbPssKb` | {'int': 3468} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 830} |
| `kind` | {'str': 830} |
| `source` | {'str': 830} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3468 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
