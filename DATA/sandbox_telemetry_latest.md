# sandbox_telemetry_parse — 2026-12-14 19:31:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1861012 lines=4104
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1817 |
| `process_role_sample` | 1817 |
| `store_fuse_start` | 462 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1817} |
| `chromeGpuPssKb` | {'int': 1817} |
| `chromeOtherPssKb` | {'int': 1817} |
| `chromeProcesses` | {'int': 1817} |
| `chromeProfiles` | {'int': 1817} |
| `chromeRendererMaxPssKb` | {'int': 1817} |
| `chromeRendererPssKb` | {'int': 1817} |
| `chromeRenderers` | {'int': 1817} |
| `chromeTabs` | {'int': 1817} |
| `chromeTabsProbedProfiles` | {'int': 1817} |
| `chromeUtilityPssKb` | {'int': 1817} |
| `desktopPssKb` | {'int': 1817} |
| `hostPssKb` | {'int': 1817} |
| `kind` | {'str': 1817} |
| `memAvailableKb` | {'int': 1817} |
| `memTotalKb` | {'int': 1817} |
| `otherPssKb` | {'int': 1817} |
| `processes` | {'int': 1817} |
| `pssFallbackProcesses` | {'int': 1817} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1817} |
| `boundedLogPssKb` | {'int': 1817} |
| `boxNodeOtherPssKb` | {'int': 1817} |
| `cookiePersistPssKb` | {'int': 1817} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1817} |
| `execDaemonWindowProcesses` | {'int': 1817} |
| `execDaemonWindowPssKb` | {'int': 1817} |
| `kind` | {'str': 1817} |
| `playwrightServerPssKb` | {'int': 1817} |
| `playwrightWorkerPssKb` | {'int': 1817} |
| `sandHostPssKb` | {'int': 1817} |
| `sessionSyncPssKb` | {'int': 1817} |
| `supervisorPssKb` | {'int': 1817} |
| `uaGovernorPssKb` | {'int': 1817} |
| `unrecognizedNodeProcesses` | {'int': 1817} |
| `unrecognizedNodePssKb` | {'int': 1817} |
| `webBotAuthPssKb` | {'int': 1817} |
| `windowRouterPssKb` | {'int': 1817} |
| `xfcePanelPssKb` | {'int': 1817} |
| `xvfbPssKb` | {'int': 1817} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 462} |
| `kind` | {'str': 462} |
| `source` | {'str': 462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1817 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
