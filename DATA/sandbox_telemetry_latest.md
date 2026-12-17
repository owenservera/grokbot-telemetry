# sandbox_telemetry_parse — 2026-12-17 14:46:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4844127 lines=10520
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4723 |
| `process_role_sample` | 4723 |
| `store_fuse_start` | 1064 |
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
| `chromeBrowserPssKb` | {'int': 4723} |
| `chromeGpuPssKb` | {'int': 4723} |
| `chromeOtherPssKb` | {'int': 4723} |
| `chromeProcesses` | {'int': 4723} |
| `chromeProfiles` | {'int': 4723} |
| `chromeRendererMaxPssKb` | {'int': 4723} |
| `chromeRendererPssKb` | {'int': 4723} |
| `chromeRenderers` | {'int': 4723} |
| `chromeTabs` | {'int': 4723} |
| `chromeTabsProbedProfiles` | {'int': 4723} |
| `chromeUtilityPssKb` | {'int': 4723} |
| `desktopPssKb` | {'int': 4723} |
| `hostPssKb` | {'int': 4723} |
| `kind` | {'str': 4723} |
| `memAvailableKb` | {'int': 4723} |
| `memTotalKb` | {'int': 4723} |
| `otherPssKb` | {'int': 4723} |
| `processes` | {'int': 4723} |
| `pssFallbackProcesses` | {'int': 4723} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4723} |
| `boundedLogPssKb` | {'int': 4723} |
| `boxNodeOtherPssKb` | {'int': 4723} |
| `cookiePersistPssKb` | {'int': 4723} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4723} |
| `execDaemonWindowProcesses` | {'int': 4723} |
| `execDaemonWindowPssKb` | {'int': 4723} |
| `kind` | {'str': 4723} |
| `playwrightServerPssKb` | {'int': 4723} |
| `playwrightWorkerPssKb` | {'int': 4723} |
| `sandHostPssKb` | {'int': 4723} |
| `sessionSyncPssKb` | {'int': 4723} |
| `supervisorPssKb` | {'int': 4723} |
| `uaGovernorPssKb` | {'int': 4723} |
| `unrecognizedNodeProcesses` | {'int': 4723} |
| `unrecognizedNodePssKb` | {'int': 4723} |
| `webBotAuthPssKb` | {'int': 4723} |
| `windowRouterPssKb` | {'int': 4723} |
| `xfcePanelPssKb` | {'int': 4723} |
| `xvfbPssKb` | {'int': 4723} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1064} |
| `kind` | {'str': 1064} |
| `source` | {'str': 1064} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4723 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
