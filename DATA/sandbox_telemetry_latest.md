# sandbox_telemetry_parse — 2026-12-18 23:22:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6242687 lines=13547
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6089 |
| `process_role_sample` | 6089 |
| `store_fuse_start` | 1359 |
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
| `chromeBrowserPssKb` | {'int': 6089} |
| `chromeGpuPssKb` | {'int': 6089} |
| `chromeOtherPssKb` | {'int': 6089} |
| `chromeProcesses` | {'int': 6089} |
| `chromeProfiles` | {'int': 6089} |
| `chromeRendererMaxPssKb` | {'int': 6089} |
| `chromeRendererPssKb` | {'int': 6089} |
| `chromeRenderers` | {'int': 6089} |
| `chromeTabs` | {'int': 6089} |
| `chromeTabsProbedProfiles` | {'int': 6089} |
| `chromeUtilityPssKb` | {'int': 6089} |
| `desktopPssKb` | {'int': 6089} |
| `hostPssKb` | {'int': 6089} |
| `kind` | {'str': 6089} |
| `memAvailableKb` | {'int': 6089} |
| `memTotalKb` | {'int': 6089} |
| `otherPssKb` | {'int': 6089} |
| `processes` | {'int': 6089} |
| `pssFallbackProcesses` | {'int': 6089} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6089} |
| `boundedLogPssKb` | {'int': 6089} |
| `boxNodeOtherPssKb` | {'int': 6089} |
| `cookiePersistPssKb` | {'int': 6089} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6089} |
| `execDaemonWindowProcesses` | {'int': 6089} |
| `execDaemonWindowPssKb` | {'int': 6089} |
| `kind` | {'str': 6089} |
| `playwrightServerPssKb` | {'int': 6089} |
| `playwrightWorkerPssKb` | {'int': 6089} |
| `sandHostPssKb` | {'int': 6089} |
| `sessionSyncPssKb` | {'int': 6089} |
| `supervisorPssKb` | {'int': 6089} |
| `uaGovernorPssKb` | {'int': 6089} |
| `unrecognizedNodeProcesses` | {'int': 6089} |
| `unrecognizedNodePssKb` | {'int': 6089} |
| `webBotAuthPssKb` | {'int': 6089} |
| `windowRouterPssKb` | {'int': 6089} |
| `xfcePanelPssKb` | {'int': 6089} |
| `xvfbPssKb` | {'int': 6089} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1359} |
| `kind` | {'str': 1359} |
| `source` | {'str': 1359} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6089 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
