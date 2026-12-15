# sandbox_telemetry_parse — 2026-12-15 11:30:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2545231 lines=5588
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2483 |
| `process_role_sample` | 2483 |
| `store_fuse_start` | 614 |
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
| `chromeBrowserPssKb` | {'int': 2483} |
| `chromeGpuPssKb` | {'int': 2483} |
| `chromeOtherPssKb` | {'int': 2483} |
| `chromeProcesses` | {'int': 2483} |
| `chromeProfiles` | {'int': 2483} |
| `chromeRendererMaxPssKb` | {'int': 2483} |
| `chromeRendererPssKb` | {'int': 2483} |
| `chromeRenderers` | {'int': 2483} |
| `chromeTabs` | {'int': 2483} |
| `chromeTabsProbedProfiles` | {'int': 2483} |
| `chromeUtilityPssKb` | {'int': 2483} |
| `desktopPssKb` | {'int': 2483} |
| `hostPssKb` | {'int': 2483} |
| `kind` | {'str': 2483} |
| `memAvailableKb` | {'int': 2483} |
| `memTotalKb` | {'int': 2483} |
| `otherPssKb` | {'int': 2483} |
| `processes` | {'int': 2483} |
| `pssFallbackProcesses` | {'int': 2483} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2483} |
| `boundedLogPssKb` | {'int': 2483} |
| `boxNodeOtherPssKb` | {'int': 2483} |
| `cookiePersistPssKb` | {'int': 2483} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2483} |
| `execDaemonWindowProcesses` | {'int': 2483} |
| `execDaemonWindowPssKb` | {'int': 2483} |
| `kind` | {'str': 2483} |
| `playwrightServerPssKb` | {'int': 2483} |
| `playwrightWorkerPssKb` | {'int': 2483} |
| `sandHostPssKb` | {'int': 2483} |
| `sessionSyncPssKb` | {'int': 2483} |
| `supervisorPssKb` | {'int': 2483} |
| `uaGovernorPssKb` | {'int': 2483} |
| `unrecognizedNodeProcesses` | {'int': 2483} |
| `unrecognizedNodePssKb` | {'int': 2483} |
| `webBotAuthPssKb` | {'int': 2483} |
| `windowRouterPssKb` | {'int': 2483} |
| `xfcePanelPssKb` | {'int': 2483} |
| `xvfbPssKb` | {'int': 2483} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 614} |
| `kind` | {'str': 614} |
| `source` | {'str': 614} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2483 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
