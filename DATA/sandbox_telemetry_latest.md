# sandbox_telemetry_parse — 2026-12-15 00:47:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2082590 lines=4581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2033 |
| `process_role_sample` | 2033 |
| `store_fuse_start` | 507 |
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
| `chromeBrowserPssKb` | {'int': 2033} |
| `chromeGpuPssKb` | {'int': 2033} |
| `chromeOtherPssKb` | {'int': 2033} |
| `chromeProcesses` | {'int': 2033} |
| `chromeProfiles` | {'int': 2033} |
| `chromeRendererMaxPssKb` | {'int': 2033} |
| `chromeRendererPssKb` | {'int': 2033} |
| `chromeRenderers` | {'int': 2033} |
| `chromeTabs` | {'int': 2033} |
| `chromeTabsProbedProfiles` | {'int': 2033} |
| `chromeUtilityPssKb` | {'int': 2033} |
| `desktopPssKb` | {'int': 2033} |
| `hostPssKb` | {'int': 2033} |
| `kind` | {'str': 2033} |
| `memAvailableKb` | {'int': 2033} |
| `memTotalKb` | {'int': 2033} |
| `otherPssKb` | {'int': 2033} |
| `processes` | {'int': 2033} |
| `pssFallbackProcesses` | {'int': 2033} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2033} |
| `boundedLogPssKb` | {'int': 2033} |
| `boxNodeOtherPssKb` | {'int': 2033} |
| `cookiePersistPssKb` | {'int': 2033} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2033} |
| `execDaemonWindowProcesses` | {'int': 2033} |
| `execDaemonWindowPssKb` | {'int': 2033} |
| `kind` | {'str': 2033} |
| `playwrightServerPssKb` | {'int': 2033} |
| `playwrightWorkerPssKb` | {'int': 2033} |
| `sandHostPssKb` | {'int': 2033} |
| `sessionSyncPssKb` | {'int': 2033} |
| `supervisorPssKb` | {'int': 2033} |
| `uaGovernorPssKb` | {'int': 2033} |
| `unrecognizedNodeProcesses` | {'int': 2033} |
| `unrecognizedNodePssKb` | {'int': 2033} |
| `webBotAuthPssKb` | {'int': 2033} |
| `windowRouterPssKb` | {'int': 2033} |
| `xfcePanelPssKb` | {'int': 2033} |
| `xvfbPssKb` | {'int': 2033} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 507} |
| `kind` | {'str': 507} |
| `source` | {'str': 507} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2033 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
