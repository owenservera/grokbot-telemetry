# sandbox_telemetry_parse — 2026-12-17 07:50:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4517169 lines=9823
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4404 |
| `process_role_sample` | 4404 |
| `store_fuse_start` | 1005 |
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
| `chromeBrowserPssKb` | {'int': 4404} |
| `chromeGpuPssKb` | {'int': 4404} |
| `chromeOtherPssKb` | {'int': 4404} |
| `chromeProcesses` | {'int': 4404} |
| `chromeProfiles` | {'int': 4404} |
| `chromeRendererMaxPssKb` | {'int': 4404} |
| `chromeRendererPssKb` | {'int': 4404} |
| `chromeRenderers` | {'int': 4404} |
| `chromeTabs` | {'int': 4404} |
| `chromeTabsProbedProfiles` | {'int': 4404} |
| `chromeUtilityPssKb` | {'int': 4404} |
| `desktopPssKb` | {'int': 4404} |
| `hostPssKb` | {'int': 4404} |
| `kind` | {'str': 4404} |
| `memAvailableKb` | {'int': 4404} |
| `memTotalKb` | {'int': 4404} |
| `otherPssKb` | {'int': 4404} |
| `processes` | {'int': 4404} |
| `pssFallbackProcesses` | {'int': 4404} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4404} |
| `boundedLogPssKb` | {'int': 4404} |
| `boxNodeOtherPssKb` | {'int': 4404} |
| `cookiePersistPssKb` | {'int': 4404} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4404} |
| `execDaemonWindowProcesses` | {'int': 4404} |
| `execDaemonWindowPssKb` | {'int': 4404} |
| `kind` | {'str': 4404} |
| `playwrightServerPssKb` | {'int': 4404} |
| `playwrightWorkerPssKb` | {'int': 4404} |
| `sandHostPssKb` | {'int': 4404} |
| `sessionSyncPssKb` | {'int': 4404} |
| `supervisorPssKb` | {'int': 4404} |
| `uaGovernorPssKb` | {'int': 4404} |
| `unrecognizedNodeProcesses` | {'int': 4404} |
| `unrecognizedNodePssKb` | {'int': 4404} |
| `webBotAuthPssKb` | {'int': 4404} |
| `windowRouterPssKb` | {'int': 4404} |
| `xfcePanelPssKb` | {'int': 4404} |
| `xvfbPssKb` | {'int': 4404} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1005} |
| `kind` | {'str': 1005} |
| `source` | {'str': 1005} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4404 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
