# sandbox_telemetry_parse — 2026-12-21 18:34:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6805672 lines=14759
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6640 |
| `process_role_sample` | 6640 |
| `store_fuse_start` | 1467 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6640} |
| `chromeGpuPssKb` | {'int': 6640} |
| `chromeOtherPssKb` | {'int': 6640} |
| `chromeProcesses` | {'int': 6640} |
| `chromeProfiles` | {'int': 6640} |
| `chromeRendererMaxPssKb` | {'int': 6640} |
| `chromeRendererPssKb` | {'int': 6640} |
| `chromeRenderers` | {'int': 6640} |
| `chromeTabs` | {'int': 6640} |
| `chromeTabsProbedProfiles` | {'int': 6640} |
| `chromeUtilityPssKb` | {'int': 6640} |
| `desktopPssKb` | {'int': 6640} |
| `hostPssKb` | {'int': 6640} |
| `kind` | {'str': 6640} |
| `memAvailableKb` | {'int': 6640} |
| `memTotalKb` | {'int': 6640} |
| `otherPssKb` | {'int': 6640} |
| `processes` | {'int': 6640} |
| `pssFallbackProcesses` | {'int': 6640} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6640} |
| `boundedLogPssKb` | {'int': 6640} |
| `boxNodeOtherPssKb` | {'int': 6640} |
| `cookiePersistPssKb` | {'int': 6640} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6640} |
| `execDaemonWindowProcesses` | {'int': 6640} |
| `execDaemonWindowPssKb` | {'int': 6640} |
| `kind` | {'str': 6640} |
| `playwrightServerPssKb` | {'int': 6640} |
| `playwrightWorkerPssKb` | {'int': 6640} |
| `sandHostPssKb` | {'int': 6640} |
| `sessionSyncPssKb` | {'int': 6640} |
| `supervisorPssKb` | {'int': 6640} |
| `uaGovernorPssKb` | {'int': 6640} |
| `unrecognizedNodeProcesses` | {'int': 6640} |
| `unrecognizedNodePssKb` | {'int': 6640} |
| `webBotAuthPssKb` | {'int': 6640} |
| `windowRouterPssKb` | {'int': 6640} |
| `xfcePanelPssKb` | {'int': 6640} |
| `xvfbPssKb` | {'int': 6640} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1467} |
| `kind` | {'str': 1467} |
| `source` | {'str': 1467} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6640 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
