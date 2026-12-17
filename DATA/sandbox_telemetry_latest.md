# sandbox_telemetry_parse — 2026-12-17 04:01:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4343509 lines=9448
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4235 |
| `process_role_sample` | 4235 |
| `store_fuse_start` | 968 |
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
| `chromeBrowserPssKb` | {'int': 4235} |
| `chromeGpuPssKb` | {'int': 4235} |
| `chromeOtherPssKb` | {'int': 4235} |
| `chromeProcesses` | {'int': 4235} |
| `chromeProfiles` | {'int': 4235} |
| `chromeRendererMaxPssKb` | {'int': 4235} |
| `chromeRendererPssKb` | {'int': 4235} |
| `chromeRenderers` | {'int': 4235} |
| `chromeTabs` | {'int': 4235} |
| `chromeTabsProbedProfiles` | {'int': 4235} |
| `chromeUtilityPssKb` | {'int': 4235} |
| `desktopPssKb` | {'int': 4235} |
| `hostPssKb` | {'int': 4235} |
| `kind` | {'str': 4235} |
| `memAvailableKb` | {'int': 4235} |
| `memTotalKb` | {'int': 4235} |
| `otherPssKb` | {'int': 4235} |
| `processes` | {'int': 4235} |
| `pssFallbackProcesses` | {'int': 4235} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4235} |
| `boundedLogPssKb` | {'int': 4235} |
| `boxNodeOtherPssKb` | {'int': 4235} |
| `cookiePersistPssKb` | {'int': 4235} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4235} |
| `execDaemonWindowProcesses` | {'int': 4235} |
| `execDaemonWindowPssKb` | {'int': 4235} |
| `kind` | {'str': 4235} |
| `playwrightServerPssKb` | {'int': 4235} |
| `playwrightWorkerPssKb` | {'int': 4235} |
| `sandHostPssKb` | {'int': 4235} |
| `sessionSyncPssKb` | {'int': 4235} |
| `supervisorPssKb` | {'int': 4235} |
| `uaGovernorPssKb` | {'int': 4235} |
| `unrecognizedNodeProcesses` | {'int': 4235} |
| `unrecognizedNodePssKb` | {'int': 4235} |
| `webBotAuthPssKb` | {'int': 4235} |
| `windowRouterPssKb` | {'int': 4235} |
| `xfcePanelPssKb` | {'int': 4235} |
| `xvfbPssKb` | {'int': 4235} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 968} |
| `kind` | {'str': 968} |
| `source` | {'str': 968} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4235 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
