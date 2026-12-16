# sandbox_telemetry_parse — 2026-12-16 03:05:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3221606 lines=7053
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3141 |
| `process_role_sample` | 3141 |
| `store_fuse_start` | 761 |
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
| `chromeBrowserPssKb` | {'int': 3141} |
| `chromeGpuPssKb` | {'int': 3141} |
| `chromeOtherPssKb` | {'int': 3141} |
| `chromeProcesses` | {'int': 3141} |
| `chromeProfiles` | {'int': 3141} |
| `chromeRendererMaxPssKb` | {'int': 3141} |
| `chromeRendererPssKb` | {'int': 3141} |
| `chromeRenderers` | {'int': 3141} |
| `chromeTabs` | {'int': 3141} |
| `chromeTabsProbedProfiles` | {'int': 3141} |
| `chromeUtilityPssKb` | {'int': 3141} |
| `desktopPssKb` | {'int': 3141} |
| `hostPssKb` | {'int': 3141} |
| `kind` | {'str': 3141} |
| `memAvailableKb` | {'int': 3141} |
| `memTotalKb` | {'int': 3141} |
| `otherPssKb` | {'int': 3141} |
| `processes` | {'int': 3141} |
| `pssFallbackProcesses` | {'int': 3141} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3141} |
| `boundedLogPssKb` | {'int': 3141} |
| `boxNodeOtherPssKb` | {'int': 3141} |
| `cookiePersistPssKb` | {'int': 3141} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3141} |
| `execDaemonWindowProcesses` | {'int': 3141} |
| `execDaemonWindowPssKb` | {'int': 3141} |
| `kind` | {'str': 3141} |
| `playwrightServerPssKb` | {'int': 3141} |
| `playwrightWorkerPssKb` | {'int': 3141} |
| `sandHostPssKb` | {'int': 3141} |
| `sessionSyncPssKb` | {'int': 3141} |
| `supervisorPssKb` | {'int': 3141} |
| `uaGovernorPssKb` | {'int': 3141} |
| `unrecognizedNodeProcesses` | {'int': 3141} |
| `unrecognizedNodePssKb` | {'int': 3141} |
| `webBotAuthPssKb` | {'int': 3141} |
| `windowRouterPssKb` | {'int': 3141} |
| `xfcePanelPssKb` | {'int': 3141} |
| `xvfbPssKb` | {'int': 3141} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 761} |
| `kind` | {'str': 761} |
| `source` | {'str': 761} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3141 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
