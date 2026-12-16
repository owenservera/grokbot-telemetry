# sandbox_telemetry_parse — 2026-12-16 23:46:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4148533 lines=9030
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4045 |
| `process_role_sample` | 4045 |
| `store_fuse_start` | 930 |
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
| `chromeBrowserPssKb` | {'int': 4045} |
| `chromeGpuPssKb` | {'int': 4045} |
| `chromeOtherPssKb` | {'int': 4045} |
| `chromeProcesses` | {'int': 4045} |
| `chromeProfiles` | {'int': 4045} |
| `chromeRendererMaxPssKb` | {'int': 4045} |
| `chromeRendererPssKb` | {'int': 4045} |
| `chromeRenderers` | {'int': 4045} |
| `chromeTabs` | {'int': 4045} |
| `chromeTabsProbedProfiles` | {'int': 4045} |
| `chromeUtilityPssKb` | {'int': 4045} |
| `desktopPssKb` | {'int': 4045} |
| `hostPssKb` | {'int': 4045} |
| `kind` | {'str': 4045} |
| `memAvailableKb` | {'int': 4045} |
| `memTotalKb` | {'int': 4045} |
| `otherPssKb` | {'int': 4045} |
| `processes` | {'int': 4045} |
| `pssFallbackProcesses` | {'int': 4045} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4045} |
| `boundedLogPssKb` | {'int': 4045} |
| `boxNodeOtherPssKb` | {'int': 4045} |
| `cookiePersistPssKb` | {'int': 4045} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4045} |
| `execDaemonWindowProcesses` | {'int': 4045} |
| `execDaemonWindowPssKb` | {'int': 4045} |
| `kind` | {'str': 4045} |
| `playwrightServerPssKb` | {'int': 4045} |
| `playwrightWorkerPssKb` | {'int': 4045} |
| `sandHostPssKb` | {'int': 4045} |
| `sessionSyncPssKb` | {'int': 4045} |
| `supervisorPssKb` | {'int': 4045} |
| `uaGovernorPssKb` | {'int': 4045} |
| `unrecognizedNodeProcesses` | {'int': 4045} |
| `unrecognizedNodePssKb` | {'int': 4045} |
| `webBotAuthPssKb` | {'int': 4045} |
| `windowRouterPssKb` | {'int': 4045} |
| `xfcePanelPssKb` | {'int': 4045} |
| `xvfbPssKb` | {'int': 4045} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 930} |
| `kind` | {'str': 930} |
| `source` | {'str': 930} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4045 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
