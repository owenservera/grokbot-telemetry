# sandbox_telemetry_parse — 2026-12-22 17:07:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7739762 lines=16791
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7551 |
| `process_role_sample` | 7551 |
| `store_fuse_start` | 1677 |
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
| `chromeBrowserPssKb` | {'int': 7551} |
| `chromeGpuPssKb` | {'int': 7551} |
| `chromeOtherPssKb` | {'int': 7551} |
| `chromeProcesses` | {'int': 7551} |
| `chromeProfiles` | {'int': 7551} |
| `chromeRendererMaxPssKb` | {'int': 7551} |
| `chromeRendererPssKb` | {'int': 7551} |
| `chromeRenderers` | {'int': 7551} |
| `chromeTabs` | {'int': 7551} |
| `chromeTabsProbedProfiles` | {'int': 7551} |
| `chromeUtilityPssKb` | {'int': 7551} |
| `desktopPssKb` | {'int': 7551} |
| `hostPssKb` | {'int': 7551} |
| `kind` | {'str': 7551} |
| `memAvailableKb` | {'int': 7551} |
| `memTotalKb` | {'int': 7551} |
| `otherPssKb` | {'int': 7551} |
| `processes` | {'int': 7551} |
| `pssFallbackProcesses` | {'int': 7551} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7551} |
| `boundedLogPssKb` | {'int': 7551} |
| `boxNodeOtherPssKb` | {'int': 7551} |
| `cookiePersistPssKb` | {'int': 7551} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7551} |
| `execDaemonWindowProcesses` | {'int': 7551} |
| `execDaemonWindowPssKb` | {'int': 7551} |
| `kind` | {'str': 7551} |
| `playwrightServerPssKb` | {'int': 7551} |
| `playwrightWorkerPssKb` | {'int': 7551} |
| `sandHostPssKb` | {'int': 7551} |
| `sessionSyncPssKb` | {'int': 7551} |
| `supervisorPssKb` | {'int': 7551} |
| `uaGovernorPssKb` | {'int': 7551} |
| `unrecognizedNodeProcesses` | {'int': 7551} |
| `unrecognizedNodePssKb` | {'int': 7551} |
| `webBotAuthPssKb` | {'int': 7551} |
| `windowRouterPssKb` | {'int': 7551} |
| `xfcePanelPssKb` | {'int': 7551} |
| `xvfbPssKb` | {'int': 7551} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1677} |
| `kind` | {'str': 1677} |
| `source` | {'str': 1677} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7551 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
