# sandbox_telemetry_parse — 2026-12-16 10:31:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3540951 lines=7739
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3452 |
| `process_role_sample` | 3452 |
| `store_fuse_start` | 825 |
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
| `chromeBrowserPssKb` | {'int': 3452} |
| `chromeGpuPssKb` | {'int': 3452} |
| `chromeOtherPssKb` | {'int': 3452} |
| `chromeProcesses` | {'int': 3452} |
| `chromeProfiles` | {'int': 3452} |
| `chromeRendererMaxPssKb` | {'int': 3452} |
| `chromeRendererPssKb` | {'int': 3452} |
| `chromeRenderers` | {'int': 3452} |
| `chromeTabs` | {'int': 3452} |
| `chromeTabsProbedProfiles` | {'int': 3452} |
| `chromeUtilityPssKb` | {'int': 3452} |
| `desktopPssKb` | {'int': 3452} |
| `hostPssKb` | {'int': 3452} |
| `kind` | {'str': 3452} |
| `memAvailableKb` | {'int': 3452} |
| `memTotalKb` | {'int': 3452} |
| `otherPssKb` | {'int': 3452} |
| `processes` | {'int': 3452} |
| `pssFallbackProcesses` | {'int': 3452} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3452} |
| `boundedLogPssKb` | {'int': 3452} |
| `boxNodeOtherPssKb` | {'int': 3452} |
| `cookiePersistPssKb` | {'int': 3452} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3452} |
| `execDaemonWindowProcesses` | {'int': 3452} |
| `execDaemonWindowPssKb` | {'int': 3452} |
| `kind` | {'str': 3452} |
| `playwrightServerPssKb` | {'int': 3452} |
| `playwrightWorkerPssKb` | {'int': 3452} |
| `sandHostPssKb` | {'int': 3452} |
| `sessionSyncPssKb` | {'int': 3452} |
| `supervisorPssKb` | {'int': 3452} |
| `uaGovernorPssKb` | {'int': 3452} |
| `unrecognizedNodeProcesses` | {'int': 3452} |
| `unrecognizedNodePssKb` | {'int': 3452} |
| `webBotAuthPssKb` | {'int': 3452} |
| `windowRouterPssKb` | {'int': 3452} |
| `xfcePanelPssKb` | {'int': 3452} |
| `xvfbPssKb` | {'int': 3452} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 825} |
| `kind` | {'str': 825} |
| `source` | {'str': 825} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3452 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
